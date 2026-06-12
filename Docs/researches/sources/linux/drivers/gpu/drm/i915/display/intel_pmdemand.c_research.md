# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pmdemand.c

## Purpose
`intel_pmdemand.c` implements PM Demand programming for display version 14 and newer. It tracks display demand parameters in an atomic global state object, derives them from bandwidth, DBUF, CDCLK, pipe, port-clock, and PHY state, then programs Punit PM Demand request registers before and after plane updates.

## Important APIs and Data Structures
- `struct pmdemand_params` holds the register payload: QCLK GV bandwidth/index, voltage index, active pipes, active DBUF slices for pre-Xe3, active non-Type-C PHY count, PLL count, CDCLK frequency, max DDI clock, and scaler count for pre-Xe3.
- `struct intel_pmdemand_state` embeds `struct intel_global_state`, stores persistent `ddi_clocks[]`, tracks `active_combo_phys_mask`, and owns the computed `params`.
- `intel_pmdemand_init_early()` initializes the lock and waitqueue; `intel_pmdemand_init()` allocates the global state object and installs duplicate/destroy callbacks.
- `intel_pmdemand_atomic_check()` decides whether a PM Demand update is needed, obtains related global states, computes new parameters, and serializes or locks the PM Demand global state.
- `intel_pmdemand_pre_plane_update()` and `intel_pmdemand_post_plane_update()` program demand values around the actual plane update.
- `intel_pmdemand_program_dbuf()` performs an init-sequence DBUF-only update on pre-Xe3 platforms.
- `intel_pmdemand_update_port_clock()`, `intel_pmdemand_update_phys_mask()`, and `intel_pmdemand_init_pmdemand_params()` maintain or read back persistent PM Demand state.

## Control Flow
Initialization creates a zeroed global state and applies a display workaround that disables DMD response timeout when required. Atomic checking is skipped before display version 14 and skipped when bandwidth, DBUF, CDCLK, port clock, or non-Type-C connector PHY state has not changed. When an update is needed, the code reads the new bandwidth, DBUF, and CDCLK states, computes peak QGV bandwidth, active pipe count, active DBUF count, voltage level, CDCLK MHz, max DDI clock, active non-Type-C PHY count, PLL estimate, and scaler estimate.

Programming is protected by `display->pmdemand.lock`. Before issuing a new request, the code waits for any previous transaction and inflight status to clear. Pre-plane programming writes the maximum of old and new values so the firmware is prepared for either side of the transition; if the global state is not serialized, it also considers the current register fields to account for concurrent atomic commits. Post-plane programming writes the new values, or the maximum of new and current values for non-serialized updates. A request is initiated only when either request register changed, then completion is waited through a waitqueue or polling on Lunar Lake display version 20.

Readout through `intel_pmdemand_init_pmdemand_params()` extracts the current firmware-facing fields from the request registers and populates the state copy, with different active-pipe/scaler handling for Xe3 and pre-Xe3.

## Dependencies
The file depends on i915 atomic global state helpers, bandwidth state (`intel_bw_*`), DBUF/watermark state (`intel_dbuf_*`), CDCLK state (`intel_cdclk_*`), display MMIO helpers, register field definitions, connector/encoder helpers, display workarounds, jiffies/waitqueue helpers, tracing, and platform stepping/display-version predicates.

## Integration Points
- Atomic check code calls `intel_pmdemand_atomic_check()` after related global states have been prepared.
- CRTC and connector atomic state provide port clocks and active encoder/PHY transitions.
- Bandwidth, DBUF, and CDCLK subsystems expose change predicates and new-state accessors consumed here.
- Commit sequencing calls pre-plane and post-plane PM Demand hooks around plane updates.
- Display interrupt or response handling is expected to wake `display->pmdemand.waitqueue` when firmware clears the request bit on platforms using the waitqueue path.

## Risks
The PM Demand register protocol is serialized through a software mutex but also has non-serialized atomic commit cases; using old/new values without considering current registers would risk underprogramming demand. Active PHY tracking intentionally ignores Type-C encoders and is persistent across connector modesets, so missed clear/set transitions can leave stale PHY counts. Pre-Xe3 and Xe3 field layouts differ; using the wrong masks corrupts active-pipe, DBUF, or scaler fields. Request completion timeouts are only 10 ms and produce errors if firmware response is delayed. The PLL count is an approximation based on active non-Type-C PHYs plus CDCLK PLL, with a TODO for genlock filter accounting.

## Test and Build Signals
Build signals include availability of PM Demand register masks, atomic global state helpers, and DBUF/CDCLK/BW accessors. Runtime signals include DRM errors for previous-transaction failures or PM Demand response timeouts, and debug logs showing initiated request values. Useful validation covers display version 14+, Lunar Lake polling behavior, Xe3 field layout, modesets that change DBUF/CDCLK/bandwidth, fastsets or flips that alter port clocks, connector moves between Type-C and combo PHYs, concurrent non-modeset atomic commits, and display init DBUF programming.
