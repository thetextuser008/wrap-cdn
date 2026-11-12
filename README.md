# Cloudflare WARP Self-Hosted CDN Package

This folder contains all required binary packages, keys, and installation scripts to deploy and use your own CDN for Cloudflare WARP across GitHub Actions runner shards.

## 📦 Included Files
- `pubkey.gpg` — Cloudflare Official APT Archive Signing Key
- `cloudflare-warp_jammy_amd64.deb` — Official Client for Ubuntu 22.04 LTS (Jammy)
- `cloudflare-warp_noble_amd64.deb` — Official Client for Ubuntu 24.04 LTS (Noble)
- `cloudflare-warp.deb` — Universal alias for fast fallback
- `install_warp.sh` — Fast automated installer script with automatic TUN + SOCKS fallback

---

## 🚀 How to Host on Your Own CDN

### Option A: Cloudflare Pages (Recommended - Free, Global Edge CDN, Zero Egress)
1. In your Cloudflare Dashboard, go to **Workers & Pages** -> **Create application** -> **Pages**.
2. Connect this repository or direct upload this `warp-cdn` directory (e.g. `npx wrangler pages deploy e:\BOXOFFICETRACKER\IndiaV2\warp-cdn --project-name=my-warp-cdn`).
3. Your assets will immediately be live globally at:
   `https://my-warp-cdn.pages.dev/cloudflare-warp_jammy_amd64.deb`
   `https://my-warp-cdn.pages.dev/install_warp.sh`

### Option B: GitHub Releases (Zero Cost)
1. Create a release (e.g. `v1.0.0`) in your repo (`MintBox04/AllindiaAdvance-data` or any repo).
2. Attach `cloudflare-warp_jammy_amd64.deb` and `install_warp.sh` to the release assets.
3. Access directly via:
   `https://github.com/<owner>/<repo>/releases/download/v1.0.0/cloudflare-warp_jammy_amd64.deb`

---

## ⚡ 1-Step Workflow Integration (Clean & Fast)

In your GitHub Actions workflows, replace the entire 40-line WARP block with this clean 4-line step:


