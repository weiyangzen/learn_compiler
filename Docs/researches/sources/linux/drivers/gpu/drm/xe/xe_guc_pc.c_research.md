# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_pc.c

## Purpose
Implements GuC Power Conservation outside the dedicated Render C-state wrapper: SLPC startup, shared data management, frequency limits, power profiles, RC6/MC6 residency reads, fused RP value initialization, and platform workarounds.

## Important APIs/Data Structures
- `xe_guc_pc_init()`, `xe_guc_pc_start()`, `xe_guc_pc_stop()`, and managed `xe_guc_pc_fini_hw()` control lifecycle.
- `xe_guc_pc_action_set_param()` and `xe_guc_pc_action_unset_param()` expose generic SLPC parameter H2G calls.
- Frequency APIs include actual/current/RP0/RPa/RPe/RPn getters plus min/max getters/setters.
- `xe_guc_pc_apply_flush_freq_limit()` and `xe_guc_pc_remove_flush_freq_limit()` implement a WA-specific temporary max-frequency cap.
- `xe_guc_pc_set_power_profile()` and `xe_guc_pc_get_power_profile()` manage SLPC profiles.
- Shared data access goes through `slpc_shared_data_read()` and `slpc_shared_data_write()` over `pc->bo->vmap`.

## Control Flow
Early init reads fused RP values with forcewake held. Full init allocates the SLPC shared-data BO, initializes `freq_lock`, sets the default profile, and registers hardware cleanup. Start takes forcewake, handles `skip_guc_pc` by requesting max frequency manually, otherwise zeroes shared data, writes size, sends an SLPC reset action with the BO GGTT address, waits for `SLPC_GLOBAL_STATE_RUNNING`, applies platform defaults, adjusts GuC min/max bounds, restores user-requested min/max, initializes pcode frequency tables, applies MERT caps, sets compute strategy, and sets the cached power profile. Stop marks frequency control unavailable. Frequency set/get paths lock `freq_lock`, query task state when needed, validate bounds, and send SLPC parameter changes.

## Dependencies
Depends on GuC SLPC action ABI, Xe BO/map helpers, CT send/blocking send, forcewake, MMIO registers, pcode, GT idle/throttle helpers, runtime PM, SR-IOV checks, generated workaround tables, and platform/version checks.

## Integration Points
Debugfs prints PC state. PMU uses actual and current frequency getters. Sysfs/debugfs-style power controls use min/max/profile APIs. `xe_guc_rc.c` coordinates GuC RC mode with SLPC. `xe_gt_idle.c` uses C-state and residency hooks. Flush paths can temporarily cap frequency for workaround `22019338487`.

## Risks
This code is highly timing and platform sensitive. SLPC reset wait has normal and extended timeouts, and failure disables dynamic frequency and sleep states. Min/max setters return `-EAGAIN` during reset through `freq_ready`. Workaround caps must restore stashed values correctly or user frequency requests can be lost. MMIO frequency decoding differs by platform and media versus render GT.

## Test/Build Signals
Build validates many platform and ABI constants. Runtime signals include successful GuC PC start, stable debugfs `guc_pc`, PMU frequency readings, min/max sysfs behavior, RC6/MC6 residency movement, pcode table initialization, and no warnings from MERT/flush cap transitions.
