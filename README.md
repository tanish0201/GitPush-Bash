# GitPush Bash

**Push whole folders to GitHub from your browser, with no Git install and no command line.**

GitPush Bash is a single-page uploader with a terminal-style log. Connect your GitHub account, pick a repository, drop in your project and push.

<img width="1573" height="790" alt="image" src="https://github.com/user-attachments/assets/3e5889fc-af10-4c4b-a47f-7f9dec00ca2a" />


## Features

- **Bulk upload:** drag and drop entire folders, with the directory structure preserved.
- **Single commit:** all files go up together. An empty repository gets one extra initial commit.
- **Repository and branch control:** choose an existing repository or create one, pick or name a branch, and optionally upload into a subfolder.
- **Ignore rules:** `node_modules`, `.git`, `.DS_Store`, `__pycache__` and `.env` are skipped by default. `dist` can be switched on.
- **Terminal panel:** follow each step of the push, or type `help`, `status`, `ls`, `repo`, `push` or `clear`.
- **Demo Mode:** try a simulated push without a token.

## Getting started

No build step or server is needed. You need an internet connection, as styles, icons and fonts load from CDNs.

1. Download or clone this repository.
2. Open `gitpush_bash_one_click_github_bulk_uploader.html` in a modern browser.

```bash
git clone https://github.com/tanish0201/GitPush-Bash.git
```

## Usage

1. **Connect GitHub:** paste a Personal Access Token and click **Connect GitHub**.
2. **Choose a repo:** select the repository and branch.
3. **Upload:** drop your folders and files.
4. **Push:** write a commit message and submit.

## Getting a token

[Create a classic token](https://github.com/settings/tokens/new?scopes=repo&description=GitPush%20Bash) with the `repo` scope and an expiration date, then copy it into the app.

## Security notes

- Your token is sent to `api.github.com` for authorization.
- **Remember token in this browser** stores it unencrypted in `localStorage`. Leave it unchecked on shared computers.
- Ignore rules match exact file or folder names. `.env` is skipped, but files such as `.env.local` are **not**, so check the file list before pushing.

## Deployment

The included `netlify.toml` deploys the project to Netlify as a static site and serves the app at the root URL.

## Built with

HTML, JavaScript, Tailwind CSS, Lucide icons and the GitHub REST API.
