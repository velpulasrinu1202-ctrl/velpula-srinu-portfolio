VELPULA SRINU — PORTFOLIO + LIVE ADMIN
=====================================

This project uses HTML/CSS/JS + GitHub + Netlify. No Firebase.

IMPORTANT:
The admin panel writes projects.json and uploaded image files to GitHub through a Netlify Function.
Never put a GitHub token or OAuth client secret in HTML/JavaScript.

1) CREATE A GITHUB REPOSITORY
- Sign in to GitHub.
- Create a new repository, for example: velpula-srinu-portfolio
- Upload all files/folders from this ZIP to the repository root.
- Ensure the default branch is named "main" (or change GITHUB_BRANCH below).

2) CREATE A GITHUB OAUTH APP
- GitHub Settings → Developer settings → OAuth Apps → New OAuth App.
- Application name: Velpula Srinu Portfolio Admin
- Homepage URL: your Netlify site URL (after you create the Netlify site)
- Authorization callback URL:
  https://YOUR-SITE-NAME.netlify.app/.netlify/functions/auth-callback
- Register the app. Copy Client ID and generate a Client Secret.

3) DEPLOY ON NETLIFY
- Netlify → Add new site → Import an existing project → GitHub.
- Select your portfolio repository.
- Build command: leave blank.
- Publish directory: .
- Deploy.

4) ADD NETLIFY ENVIRONMENT VARIABLES
Netlify site → Site configuration → Environment variables → Add:
GITHUB_CLIENT_ID       = your OAuth Client ID
GITHUB_CLIENT_SECRET   = your OAuth Client Secret
GITHUB_OWNER           = your GitHub username
GITHUB_REPO            = velpula-srinu-portfolio (exact repository name)
GITHUB_BRANCH          = main
GITHUB_ALLOWED_USER    = your GitHub username

After adding variables, trigger a fresh deploy (Deploys → Trigger deploy).

5) UPDATE OAUTH APP HOMEPAGE
If you created the OAuth App before knowing your final Netlify URL, edit its Homepage URL and callback URL to match your live site.

6) OPEN ADMIN
Visit https://YOUR-SITE-NAME.netlify.app/admin/
Click Continue with GitHub and sign in with the authorized GitHub account.
Add projects. They will be committed to GitHub; Netlify automatically deploys the update.

HOW TO USE
- Project title and category are required/optional as labelled.
- Upload JPG, PNG or WEBP image under 5 MB.
- Edit and delete existing projects from the list.
- Public projects appear in the Work section after Netlify finishes deploying.

SECURITY NOTES
- Keep GITHUB_CLIENT_SECRET only in Netlify environment variables.
- Use a private repository if you prefer; Netlify must have access to it.
- The OAuth app asks for the repo scope because it needs to commit project content.
- This starter checks the signed-in GitHub username against GITHUB_ALLOWED_USER.
- For a public portfolio, visitors do not need GitHub login.
- If GitHub's OAuth screen shows a different permission wording, review it before authorizing.
- This starter is designed for a single site owner, not multi-user team editing.

PERSONAL DETAILS INCLUDED
Name: Velpula Srinu
Education: Diploma 2nd Year, CSE (Pursuing)
Email: velpulasrinu1202@gmail.com
Phone: 7989007583 (not shown publicly by default)
