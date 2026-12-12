# Standardized 6-Host Minecraft Benchmark Methodology (2026)

Every host in this repository is tested with the **exact same software stack, world seed, region, and workload** so results are apples-to-apples, honest, and verifiable on video and in raw logs.

---

## 1. Test Environment Standardization

- **Hosts Tested:** Pine Hosting, Apex Hosting, BisectHosting (specify Budget vs. Premium), PebbleHost (specify Budget vs. Premium), Hostinger (Game VPS), Godlike.Host.
- **Plan Tier:** Comparable **6GB or 8GB RAM** tier (record exact monthly renewal price *without* promo codes, plus discounted first-month price separately).
- **Region:** Nearest **US East or US Central** node on every host (record exact city/datacenter and ping from the same test machine).
- **Server Software:** Identical build of **Paper 1.21.x** (vanilla/plugin benchmark) and **Better MC / Fabric modpack** (modded benchmark).
- **World Seed:** Fixed seed (`-4172144997902289642`) on every host.

---

## 2. The 5 Measurements Recorded Per Host (15 Minutes Each)

### Test A: Cold Boot Time (`boot_seconds`)
1. Fresh install of the exact same Paper / Modpack version.
2. Start stopwatch when clicking **Start** in the control panel.
3. Stop stopwatch when `Done (X.XXXs)! For help, type "help"` appears in console.
4. Run twice; record the second boot (warm cache) and first boot separately.

### Test B: Chunk Generation Stress Test (`chunky_cps` & `min_tps`)
1. Install **Chunky** + **Spark** plugins/mods.
2. Run:
   ```text
   /spark profiler start
   /chunky radius 1500
   /chunky start
   ```
3. Record:
   - Total seconds to finish generating a 1,500-block radius (`chunky_seconds`).
   - Average chunks/second (`chunky_cps`).
   - Lowest 10-second TPS and average MSPT reported by `/spark tps` and `/spark profiler stop` (save the public Spark URL!).

### Test C: Control Panel & Modpack Install Friction (`modpack_install_sec`, `panel_score`)
1. Time how many clicks and seconds it takes to install a CurseForge or Modrinth modpack from scratch.
2. Verify whether **automated daily backups, SFTP access, sub-users, and version switching** are included free or locked behind paid add-ons.

### Test D: Live Support Ticket Test (`support_reply_min`, `support_human`)
1. Open an identical, realistic technical ticket on every host (e.g., *"My Fabric server crashed after adding Sodium/Lithium on the server side—can you tell me which mod caused the crash and confirm the CPU model on my node?"*).
2. Record:
   - Exact minutes until first **non-bot** reply.
   - Whether the agent diagnosed the actual issue accurately (`yes` / `partial` / `bot_loop`).

### Test E: Cancellation & Billing Audit (`cancel_friction`)
1. Attempt to cancel auto-renewal immediately inside the billing portal.
2. Record whether cancellation is **1-click self-serve**, requires a **support ticket**, or leaves a separate **PayPal recurring billing agreement** active.

---

## 3. Publishing Rules

- **Never omit a host's strengths or Pine Hosting's real trade-offs** (such as regional coverage outside NA/EU/AU).
- Attach screenshot or Spark URL evidence for every published number in [`data/minecraft-2026.csv`](./data/minecraft-2026.csv).
- Re-run tests quarterly or whenever a host upgrades its CPU generation or panel.
