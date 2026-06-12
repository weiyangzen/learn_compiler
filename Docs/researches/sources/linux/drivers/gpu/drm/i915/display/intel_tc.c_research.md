# Research: sources/linux/drivers/gpu/drm/i915/display/intel_tc.c

## Purpose
Implements Type-C display port management for Intel display encoders. It models Type-C port mode, PHY ownership, TC-cold power blocking, HPD live-state interpretation, lane and pin assignment, link reference tracking, delayed PHY disconnect, and DP-alt link reset handling across ICL, TGL, ADLP, and Xe_LPDP/MTL+ hardware families.

## Important APIs/Data Structures
- `enum tc_port_mode` tracks disconnected, Thunderbolt alt, DP alt, and legacy modes.
- `struct intel_tc_phy_ops` abstracts platform operations: cold-off domain, HPD live status, readiness, ownership, hardware state, connect/disconnect, and init.
- `struct intel_tc_port` stores the digital port, selected ops, mutex, wakeref, delayed works, link refcount, legacy flag, mode/init mode, FIA information, pin assignment, and max lane count.
- Public APIs include `intel_tc_port_init()`, `intel_tc_port_cleanup()`, `intel_tc_port_init_mode()`, `intel_tc_port_sanitize_mode()`, `intel_tc_port_lock()`, `intel_tc_port_unlock()`, `intel_tc_port_get_link()`, `intel_tc_port_put_link()`, `intel_tc_port_connected()`, `intel_tc_port_link_reset()`, and lane/pin query helpers.

## Control Flow
Initialization allocates `struct intel_tc_port`, chooses PHY ops by display version, loads FIA mapping, initializes delayed work, and reads initial hardware mode. Mode detection combines HPD live state with PHY readiness/ownership. The target mode is selected from live state or a default legacy/TBT mode, then the platform-specific connect path blocks TC-cold, requests ownership or TCSS power if needed, reads pin/lane configuration, and verifies required lanes for DP-alt.

The main locking contract is `tc->lock` plus `link_refcount`. `intel_tc_port_lock()` cancels pending disconnect work and updates mode if no link is held. `intel_tc_port_get_link()` acquires and references the link for AUX/modeset use; `intel_tc_port_put_link()` drops the reference and flushes delayed disconnect work. Unlock queues delayed PHY disconnect when the port is idle. Resume/load sanitization keeps active ports locked and disconnects inactive PHYs.

DP-alt disconnect handling can queue a delayed link reset. The reset work builds an internal atomic state, marks active CRTC connectors changed, and commits if the port still needs reset.

## Dependencies
- DRM print and atomic modeset infrastructure.
- Display power domains, DDI buffer control, AUX power, HPD register state, DP/MST helpers, modeset locking, and display register definitions.
- Platform-specific register headers: `intel_cx0_phy_regs.h`, `intel_dkl_phy_regs.h`, `intel_mg_phy_regs.h`, plus common display register headers.
- Linux delayed work, mutexes, polling helpers, and ref tracking.

## Integration Points
- Digital ports store `dig_port->tc` and query TC state before AUX, link training, HPD handling, and modesets.
- `intel_tc_port_connected()` intentionally reports connected only when the port is both physically present and usable by display.
- Lane count and pin assignment feed DP link capability decisions through `intel_tc_port_max_lane_count()` and `intel_tc_port_set_fia_lane_count()`.
- Power management uses `intel_tc_cold_requires_aux_pw()`, TC-cold domains, display core power, and port DDI lane domains.
- Debug output is exposed through `intel_tc_info()`.

## Risks
- The mode/ownership state machine is concurrency-sensitive; missing the mutex or mishandling `link_refcount` can disconnect an active PHY or leak TC-cold power.
- Platform ops differ in where ownership and readiness live: ICL uses FIA/IOM registers, ADLP uses DDI buffer ownership, and Xe_LPDP adds TCSS power request/ack handling.
- HPD live status may momentarily disagree with VBT legacy flags; the code repairs the flag only under constrained conditions.
- DP-alt lane count can change on disconnect, especially on newer platforms where pin assignment may become none.
- Delayed link reset and delayed PHY disconnect work must be canceled/flushed during suspend and cleanup to avoid stale work on freed ports.

## Test/Build Signals
- Build failures usually indicate register macro drift, power-domain enum changes, or prototype mismatches with DP/DDI helpers.
- Runtime signals include `drm_dbg_kms()` mode transition logs, PHY ready timeouts, ownership warnings, AUX power warnings, and link-reset work messages.
- Test scenarios should cover boot/resume state readout, legacy port mismatch repair, DP-alt lane reductions, TBT-alt mode, MST active streams, forced disconnect, suspend cleanup, and HPD disconnect link reset.
