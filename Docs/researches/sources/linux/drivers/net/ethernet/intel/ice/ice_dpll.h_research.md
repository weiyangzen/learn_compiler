# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_dpll.h

## Purpose
`ice_dpll.h` declares the ICE driver's DPLL state model and lifecycle interface. It centralizes register bit definitions used by recovered-clock support, pin and DPLL bookkeeping structures, and compile-time stubs for builds without PTP clock support.

## Important APIs and Data Structures
- `ICE_DPLL_RCLK_NUM_MAX` bounds recovered-clock parent arrays.
- `ICE_CGU_R10`, `ICE_CGU_R11`, and related bit masks define CGU register fields used for SyncE recovered-clock mux state on E825C-class hardware.
- `enum ice_dpll_pin_sw` names the two software-controlled connector indices used for SMA/U.FL pin pairs.
- `struct ice_dpll_pin_work` carries asynchronous DPLL pin create/delete notifier work.
- `struct ice_dpll_pin` stores each pin's dpll object, PF pointer, reference tracker, optional firmware node, notifier, hardware index, parent indices, flags, state, properties, frequency, phase data, software-pin backing input/output pointers, direction, status, reference-sync peer, and visibility/activity flags.
- `struct ice_dpll` stores one DPLL device's subsystem object, PF pointer, tracker, DPLL index, selected input tracking, reference state, mode, phase offsets, priority array, lock status, active/previous input pins, and registered ops.
- `struct ice_dplls` is the PF-level container for all DPLL state: workers, locks, completion, EEC/PPS devices, input/output/software/RCLK pins, counts, clock ID, phase ranges, polling counters, and generic-board flag.
- Public declarations are `ice_dpll_init(struct ice_pf *pf)` and `ice_dpll_deinit(struct ice_pf *pf)` under `CONFIG_PTP_1588_CLOCK`.

## Control Flow
- The header itself has no executable control flow beyond `#if IS_ENABLED(CONFIG_PTP_1588_CLOCK)`.
- With PTP support enabled, users of the header call the real initialization and deinitialization functions implemented in `ice_dpll.c`.
- Without PTP support, the inline stubs make DPLL setup and teardown compile away.
- The structures are populated during `ice_dpll.c` initialization, mutated through dpll callbacks and periodic work, and released during deinit.

## Dependencies
- Includes `ice.h`, which provides `struct ice_pf` and core ICE type dependencies.
- Uses Linux DPLL subsystem types such as `struct dpll_pin`, `struct dpll_device`, `dpll_tracker`, `struct dpll_pin_properties`, `enum dpll_pin_direction`, `enum dpll_lock_status`, and `enum dpll_mode`.
- Uses kernel work/notifier/completion/mutex/fwnode concepts through structure fields.
- Register masks depend on common kernel bit macros such as `GENMASK()` and `BIT()`.

## Integration Points
- Included by ICE code that needs to initialize, deinitialize, or inspect PF DPLL state.
- Serves as the contract between `ice_dpll.c` and broader PF state embedded in `struct ice_pf`.
- The stub behavior is the integration boundary for kernels built without PTP clock support.
- The CGU register masks are consumed by E825C-specific recovered-clock code in `ice_dpll.c`.

## Risks
- Structure fields encode several parallel arrays (`flags`, `state`, `parent_idx`) bounded by `ICE_DPLL_RCLK_NUM_MAX`; callers must keep parent counts within that bound.
- The `input` and `output` pointers in `struct ice_dpll_pin` are only meaningful for software pins, so generic pin code must avoid assuming they are always valid.
- Conditional stubs mean call sites may compile without runtime DPLL behavior; tests that only build non-PTP configurations will not exercise the real subsystem.
- Many fields are protected by `pf->dplls.lock` in implementation, but the header does not enforce locking discipline.

## Test and Build Signals
- A kernel build with `CONFIG_PTP_1588_CLOCK=y/m` should compile the real DPLL entry points from `ice_dpll.c`.
- A build without PTP support should still compile ICE call sites because the inline stubs are available.
- Static checks should verify that field names and enum values match the implementation's callback and initialization paths.
- Runtime validation is indirect: successful DPLL device registration and cleanup in `ice_dpll.c` confirms that the declared containers are correctly initialized and consumed.
