Deploying the full Flask app to Vercel (container)
-----------------------------------------------

This project can be deployed to Vercel using a Docker container. Note: Vercel's Docker support may have limits on free accounts — check Vercel plan details.

Important notes before you deploy
- SQLite is file-based and will not persist across ephemeral containers. Use a managed Postgres database and set `DATABASE_URL` in Vercel environment variables.
- The app supports reading `DATABASE_URL` and normalizes `postgres://` → `postgresql://`.
- The repo includes `Dockerfile` and `vercel.json` so Vercel will build the container.
- By default the app will run `db.create_all()` on startup if `AUTO_INIT_DB` is not set to `false`.

Step-by-step
1. Push this repository to GitHub.
2. Go to https://vercel.com and import the GitHub repository.
3. When configuring the project, Vercel will detect `vercel.json` and use the Docker builder.
4. In the project Settings -> Environment Variables, add:
   - `DATABASE_URL` (your Postgres connection string)
   - `SECRET_KEY` (optional but recommended)
   - `AUTO_INIT_DB` = `true` (or `false` if you prefer to initialize manually)
5. Deploy. Vercel will build the Docker image and run the container.

If you need to initialize the database manually, set `AUTO_INIT_DB=false` and run a one-off job against your Postgres instance to create tables, or temporarily enable `AUTO_INIT_DB=true` and redeploy.

Limitations and alternatives
- If you need persistent file storage or prefer an easier host for Python apps, use Railway, Render, or PythonAnywhere.
