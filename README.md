# The Growth Step — website

Source for [thegrowthstep.com](https://thegrowthstep.com), the site of The Growth Step, a Pune studio for local businesses.

It's a single static page (`index.html`) with no build step.

## Deploy on Cloudflare Pages
1. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git.
2. Pick this repo. Framework preset: **None**. Build command: *(leave empty)*. Output directory: `/`.
3. Deploy, then add `thegrowthstep.com` under Custom domains.

Every push to `main` redeploys automatically.
