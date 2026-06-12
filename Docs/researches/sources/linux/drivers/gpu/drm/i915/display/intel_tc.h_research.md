# Research: sources/linux/drivers/gpu/drm/i915/display/intel_tc.h

## Purpose
Publishes the Type-C display-port management interface used by i915 display encoders, AUX/link-training code, HPD paths, and debug reporting.

## Important APIs/Data Structures
- `enum intel_tc_pin_assignment` mirrors hardware pin-assignment encodings in `PORT_TX_DFLEXPA1` and `TCSS_DDI_STATUS`; comments document lane, USB, rate, cable, and standard-specific constraints.
- Mode query helpers: `intel_tc_port_in_tbt_alt_mode()`, `intel_tc_port_in_dp_alt_mode()`, `intel_tc_port_in_legacy_mode()`, and `intel_tc_port_handles_hpd_glitches()`.
- Connection and capability helpers: `intel_tc_port_connected()`, `intel_tc_port_get_pin_assignment()`, `intel_tc_port_max_lane_count()`, and `intel_tc_port_set_fia_lane_count()`.
- Lifetime/state APIs: init, cleanup, init-mode readout, sanitize, lock/unlock, suspend, get/put link, ref-held query, and link reset/cancel.
- `intel_tc_cold_requires_aux_pw()` and `intel_tc_info()` expose power-domain and debug information.

## Control Flow
The header itself has no runtime flow. Its declarations define the required sequencing for callers: initialize the TC port, read/sanitize mode around driver load or resume, lock or hold a link while using the port, release it after AUX or modeset work, and clean up delayed work before freeing.

## Dependencies
- Includes `<linux/types.h>`.
- Uses forward declarations for DRM printer, CRTC state, digital port, and encoder to avoid pulling in full display headers.
- The fixed enum numeric values are a dependency on hardware register encodings.

## Integration Points
- Display encoder setup calls `intel_tc_port_init()` and cleanup calls `intel_tc_port_cleanup()`.
- DP/AUX code uses lock/get-link/put-link helpers to keep the Type-C PHY usable.
- HPD and connector detection paths use `intel_tc_port_connected()` and mode queries.
- Debugfs or diagnostic paths can call `intel_tc_info()`.

## Risks
- Changing enum values breaks direct mapping to hardware pin assignment fields.
- Misusing the lock/link API can violate the ownership and delayed-disconnect contract implemented in `intel_tc.c`.
- The header exposes many stateful operations; new callers must understand whether they need a transient lock or a persistent link reference.

## Test/Build Signals
- Compile coverage catches prototype drift.
- Runtime validation is indirect: AUX transactions, connector detect, DP-alt lane negotiation, suspend/resume, and debug output must all continue to work with TC ports.
