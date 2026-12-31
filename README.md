# nihongo — Self-Hosted Setup Guide (Free Google Sign-In & Drive Sync)

Host **nihongo** for free on GitHub Pages, Cloudflare Pages, Netlify, or Firebase Hosting, and sync your XP, streak, completed units, mastered vocabulary, and custom AAC phrases privately to your Google Drive (`appDataFolder`).

## Step 1: Host `index.html` on Free HTTPS Hosting (2 minutes)

### Option A — GitHub Pages (Recommended)
1. Create a new GitHub repository (e.g., `nihongo`).
2. Upload `index.html` to the root of the repository.
3. Go to **Settings → Pages → Build and deployment**, set **Source** to **Deploy from a branch** (`main`, `/ (root)`), and click **Save**.
4. Your app will be live at `https://<your-username>.github.io/nihongo/` (note the origin: `https://<your-username>.github.io`).

### Option B — Netlify Drop / Cloudflare Pages
- Drag and drop the folder containing `index.html` onto Netlify Drop or Cloudflare Pages to get an instant free `https://...` URL.

## Step 2: Create a Free Google Cloud OAuth Client ID (3 minutes)
1. Open [Google Cloud Console](https://console.cloud.google.com/) and create a new project (e.g., `nihongo-app`). No billing account is needed.
2. Go to **APIs & Services → Library**, search for **Google Drive API**, and click **Enable**.
3. Go to **APIs & Services → OAuth consent screen**:
   - Choose **External** (or **Google Auth Platform → Audience → External**).
   - Fill in App Name (`nihongo`) and your email.
   - Leave publishing status in **Testing** and add **your Gmail address** under **Test users**.
4. Go to **APIs & Services → Credentials → Create Credentials → OAuth client ID**:
   - Application type: **Web application**.
   - Under **Authorized JavaScript origins**, add your site origin (for example, `https://<your-username>.github.io` — no trailing slash).
   - Click **Create** and copy the **Client ID** (`...apps.googleusercontent.com`).

## Step 3: Connect Your Google Account in `nihongo`
1. Open your hosted `nihongo` URL on your tablet or computer.
2. Tap **☁️ Drive Sync** (or **Settings**).
3. Paste your **Google OAuth Client ID** and tap **Sign in with Google**.
   - *(Optional)* You can also paste your Client ID into `DEFAULT_GOOGLE_CLIENT_ID = ""` near the top of the `<script>` in `index.html` so it is pre-filled on every device automatically.
4. Approve access — `nihongo` only requests the `drive.appdata` scope, which creates a private `nihongo-state.json` file that cannot read or modify any other files in your Google Drive.

From then on, your progress auto-syncs to Google Drive whenever you earn XP, master words, or add custom phrases!
