# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/low_latency.c

## Purpose
This file detects voice/video traffic bursts and toggles firmware low-latency mode per MAC context. It also tracks explicit low-latency causes on VIFs, updates MAC power behavior for P2P clients, and manages low-latency state across stop, restart, and resume.

## Important APIs/data structures
- `iwl_mld_low_latency_init()`, `iwl_mld_low_latency_free()`, and `iwl_mld_low_latency_restart_cleanup()` manage counters and worker state.
- `iwl_mld_low_latency_update_counters()` records VO/VI packets by RX queue and firmware MAC ID.
- `iwl_mld_vif_update_low_latency()` applies or removes a cause and sends `LOW_LATENCY_CMD` if aggregate VIF state changes.
- `iwl_mld_low_latency_stop()` and `iwl_mld_low_latency_restart()` pause/resume detection.

## Control flow
Packet updates reject invalid state, stopped mode, non-VO/VI QoS frames, invalid queues, or invalid VIF IDs. Valid packets increment per-queue counters and schedule a worker every 500 ms. The worker sums counters per MAC over a 10 second active window, enables low latency immediately above threshold, disables only after the long window expires below threshold, then iterates active interfaces to update VIF low-latency causes.

## Dependencies
The file depends on `mld.h`, `iface.h`, `low_latency.h`, host-command helpers, power management, MLO retry helpers, mac80211 station/VIF state, jiffies, spinlocks, and wiphy delayed work.

## Integration points
TX/RX datapaths call counter updates. `mac80211.c` restarts detection on resume. VIF low-latency changes feed firmware `LOW_LATENCY_CMD`, MAC power updates, and EMLSR retry behavior.

## Risks
Counters are per RX queue but indexed by firmware MAC ID, so ID validity is essential. The worker assumes it is scheduled only when enough time has passed, except for forced active reevaluation. Command failure rolls back cause state, but traffic counters remain. Scans stop throughput updates elsewhere, which can affect detection timing.

## Test/build signals
Tests should cover threshold crossing, delayed disable after 10 seconds, restart cleanup, stopped mode ignoring counters, invalid queue warnings, and successful low-latency command transitions per VIF.
