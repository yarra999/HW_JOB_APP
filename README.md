# HW_JOB_APP

Installable web app (PWA) for my 2027 **hardware** internship alerts: `https://<my-github-user>.github.io/HW_JOB_APP/`

It reads `alerts.csv` from the `state` branch of `HW-JOB-LISTENER` (the GitHub user is taken from the page address,
so nothing needs editing) and syncs applied / skipped / ⭐ / 🚫 between devices through `sync/state.json` on this
repo's `data` branch.

## Tabs
`CORE 80%+` (closest to my profile) · `TARGETS` (the 90 ranked hardware companies) · `Jobright` · `Workday` ·
`Greenhouse` · `Simplify` · `TRACKER` (applied) · `ALL` (search). Every card shows its 🎯 match %.

`h1b.json` = official USCIS H-1B approval counts per employer; a company is hidden only if USCIS shows fewer than 3
approvals in every year (kept low so chip startups are not hidden). Sort button: "Most H-1B first".

## Setup on a device
1. Open the link in Chrome → ⋮ → **Install app** (iPhone: Safari → Share → Add to Home Screen).
2. ⚙️ → paste a GitHub token (fine-grained: only `HW_JOB_APP`, Contents read/write) → **Save token**.
3. ⚙️ → **🔔 Enable notifications on this device** → Allow.
