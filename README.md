# NoBSKeepr

## Dedication
For my mom, Astrid—who always trusted my knowledge and gave me the confidence to build things my own way.
The sample superuser password in this archive (`astrid1234`, paired with `admin@localnet.local`) is a small
tribute to her; change it before exposing the instance beyond a local bench.

Who taught me that the best things in life are built to last—not sealed shut, not dressed up in noise, and never
thrown away when a simple fix will do. For the steady hands, the quiet patience, and the standards you set without
ever needing to raise your voice. You showed me the value of doing things properly the first time, keeping what
matters close, and knowing the difference between real strength and show.

Every workshop, every project, every late night where something finally clicks into place carries a piece of what
you gave me. Thank you for being the anchor.

For Mom—who never needed to be loud, except the one time I tried to lie my way out of homework at thirteen, and
it cured me for good says the whole truth without turning it into a speech.

## Explanation
I work on my own schedule due to medical reasons dealing with chronic pain, and my creations are meditative to me
together with loud techno in my ears.

A slim, single-binary electronics inventory tool for home benches and small workshops. Built on
[PocketBase](https://pocketbase.io/) (`v0.43.3`) without Docker, heavy dependencies, or enterprise bloat.

## Environment & origin
Developed and tested on a minimal **Debian 13 (Trixie)** server setup (standard system utilities plus `mc`, `aptitude`,
and a few extra archivers/packers—no desktop bloat or container stacks). Most self-hosted inventory tools either eat too
much CPU and RAM on modest hardware, drag in heavy dependency chains, or skip basic things like editing parts cleanly.
NoBSKeepr is a small, core-only app built to run reliably on low-spec hardware and stay out of your way.

## What it does
- Create, edit, search, and delete electronic parts
- View starts as defualt to show only parts  `IN STOCK`
- Track quantities, packages, and storage locations
- Filter to in-stock items (`qty > 0`) for quick bench triage
- Run as a single PocketBase (`v0.43.3`) binary with minimal resource usage
- Easy to back up, inspect, and restore
- Sort options locked down to `type`, `part_number`, and `part_description` (plain-text sort only)

## What it does NOT do
- No Docker stack or multi-container orchestration
- No heavy background workers or external distributor API bloat
- No multi-tenant enterprise warehouse features or complex RBAC
- Not a 1:1 clone of PartKeepr or Binner
- No numeric/unit parsing, parametric queries, or advanced sort options

## How it was built
This project is a co-creation with Gemini. I defined the architecture, constraints, hardware limits, and core requirements,
and used Gemini to accelerate writing and iterating on the code. It was built to get the core workflow running cleanly—nothing more, nothing less.

## Quick start & trust
The release `tar.gz` uses **PocketBase `v0.43.3`** and is configured to run from `/opt/pocketbase` as `root`.

1. Extract the `tar.gz` to `/opt/pocketbase`.
2. **Don't trust my binary?** Download the official `v0.43.3` release directly from [pocketbase.io](https://pocketbase.io/)
  and overwrite the `pocketbase` binary inside `/opt/pocketbase`—everything else stays the same.
3. **Want to run as a non-root user?** Create a dedicated user, change ownership of `/opt/pocketbase` (`chown -R user:group /opt/pocketbase`),
  and update your service file or startup command accordingly.
4. Rotate the sample superuser credentials (`admin@localnet.local` / `astrid1234`) before any non-local exposure.
5. Start PocketBase (`./pocketbase update` is also supported on prebuilt binaries if you ever bump it later) and open the local web UI in your browser.

## Scope & expectations
This is a practical personal tool shared as-is. Issues and PRs that fix bugs or improve clarity are welcome; requests that add heavy
dependencies, Docker requirements, or feature bloat will likely be declined.

## License
MIT (same as PocketBase; keep PocketBase's license/attribution notice intact if distributing any bundled files).
