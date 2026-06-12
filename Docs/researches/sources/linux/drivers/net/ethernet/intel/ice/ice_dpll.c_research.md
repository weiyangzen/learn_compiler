# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_dpll.c

## Purpose
`ice_dpll.c` implements Intel ICE DPLL integration with the Linux `dpll` subsystem. It discovers board clock capabilities, registers EEC/PPS DPLL devices and their pins, exposes pin callbacks for frequency/state/priority/phase/esync/reference-sync operations, and runs periodic polling to notify userspace when lock state, active input, or phase offsets change.

The file handles two broad hardware shapes: E810-style CGU ownership with direct input/output/SMA/U.FL/recovered-clock pins, and E825C-style recovered-clock exposure through firmware-node parent pins.

## Important APIs and Data Structures
- `ice_dpll_init()` and `ice_dpll_deinit()` are the public lifecycle entry points compiled when PTP clock support is enabled by the header.
- `enum ice_dpll_pin_type` classifies direct input, output, recovered-clock input, and software-controlled SMA/U.FL pins.
- `ice_dpll_pin_ops` tables map dpll subsystem callbacks to driver handlers: `ice_dpll_input_ops`, `ice_dpll_output_ops`, `ice_dpll_rclk_ops`, `ice_dpll_pin_sma_ops`, and `ice_dpll_pin_ufl_ops`.
- `ice_dpll_ops` and `ice_dpll_pom_ops` expose DPLL device status/mode callbacks, with the latter adding phase-offset monitor controls for PPS when firmware supports measurements.
- The implementation fills the structures declared in `ice_dpll.h`: `struct ice_dplls`, `struct ice_dpll`, and `struct ice_dpll_pin`.
- Hardware-facing operations are mostly admin queue or CGU helpers such as `ice_aq_get_cgu_abilities()`, `ice_get_cgu_state()`, `ice_aq_set_input_pin_cfg()`, `ice_aq_set_output_pin_cfg()`, `ice_aq_get_cgu_ref_prio()`, `ice_aq_set_cgu_ref_prio()`, recovered-clock helpers, SMA control helpers, and E825C TSPLL helpers.

## Control Flow
- Initialization enters through `ice_dpll_init()`, dispatching E825 devices to `ice_dpll_init_e825()` and all others to `ice_dpll_init_e810()`.
- E810 initialization creates the DPLL mutex, reads CGU abilities and pin information, registers EEC and PPS `dpll_device` objects, registers direct pins and software pins, optionally starts a polling kthread worker, and sets `ICE_FLAG_DPLL`.
- E825 initialization creates only the recovered-clock-oriented path: it initializes firmware-node parent pins, registers the RCLK pin on those parents, and completes `dpll_init` so deferred notifier work can proceed.
- Pin callbacks guard reset-in-progress cases, take `pf->dplls.lock`, issue hardware commands, update cached pin state, and report detailed netlink extack strings on failures.
- Software-controlled SMA/U.FL callbacks wrap hidden backing CGU pins. They read and write the SMA control register, update active/direction state, and notify paired pins because SMA and U.FL connectors share physical routing.
- `ice_dpll_periodic_work()` polls EEC and PPS state, optionally polls PPS phase offsets, rate-limits repeated acquisition failures, sends dpll/pin notifications, and reschedules every 500 ms or quickly after errors.
- Cleanup clears `ICE_FLAG_DPLL`, stops the worker when CGU is owned, unregisters pins and DPLL devices, releases references, frees pin/priority arrays, and destroys the mutex.

## Dependencies
- Includes local ICE core headers (`ice.h`, `ice_lib.h`, `ice_trace.h`) plus kernel `linux/dpll.h` and `linux/property.h`.
- Depends on the Linux DPLL subsystem for device, pin, pin-on-pin, reference-sync, firmware-node, and notification APIs.
- Depends on PTP/CGU hardware state in `struct ice_pf`, `struct ice_hw`, `pf->ptp.port.port_num`, PCI DSN clock ID generation, and feature flags such as `ICE_F_CGU`.
- Uses firmware node properties `dpll-pin-names` and `dpll-pins` for the E825C recovered-clock parent path.
- Uses kernel work primitives: `kthread_worker`, delayed kthread work, regular workqueue for DPLL pin notifier work, mutexes, completions, and notifier blocks.

## Integration Points
- DPLL userspace control flows through the generic DPLL netlink subsystem into this file's callback tables.
- Driver initialization and teardown call `ice_dpll_init()` and `ice_dpll_deinit()` through declarations in `ice_dpll.h`.
- The recovered-clock pin is associated with the main VSI netdev through `dpll_netdev_pin_set()` and cleared at teardown.
- Hardware state changes are pushed back to userspace with `dpll_device_change_ntf()`, `dpll_pin_change_ntf()`, and `__dpll_pin_change_ntf()`.
- Trace/debug/error output integrates with ICE tracepoints and `dev_*` logging.

## Risks
- The file coordinates several lifetimes: dpll subsystem references, firmware-node pin references, workqueue items, kthread polling, and hardware ownership. Missing an unwind branch can leak references or leave registered callbacks.
- Several callbacks depend on cached `pin->flags`, `pin->state`, and `pin->direction`; stale cache could preserve or clear the wrong ESYNC/input/output bits.
- SMA/U.FL routing is subtle because one visible software pin maps to hidden input/output pins and shares control bits with its paired connector.
- `ice_dpll_init_info()` has multiple allocation paths before a common `deinit_info` label; failures after partial allocation rely on `kfree(NULL)` tolerance but still require careful future edits.
- Periodic polling disables itself after repeated CGU errors, so transient hardware/admin queue failure behavior affects observability.
- E825C firmware-node notifier work waits on `dpll_init`; ordering bugs could strand parent pin registration or leave RCLK unavailable.

## Test and Build Signals
- Build coverage requires `CONFIG_PTP_1588_CLOCK`; otherwise `ice_dpll_init()` and `ice_dpll_deinit()` are inline no-ops from the header.
- Compilation also depends on DPLL subsystem symbols and ICE hardware helper declarations matching the callback signatures used here.
- Runtime signals include successful DPLL registration logs, netlink-visible EEC/PPS devices and pins, dpll pin notifications on active-input changes, and absence of the `"DPLLs init failure"` or `"EEC/PPS DPLLs periodic work disabled"` warnings.
- Useful behavioral checks are changing pin state/frequency/priority through dpll netlink, toggling SMA/U.FL direction/state, checking recovered-clock pin-on-pin state, and enabling PPS phase-offset monitoring on firmware that supports measurements.
