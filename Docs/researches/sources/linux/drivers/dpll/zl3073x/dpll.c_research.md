# Research: sources/linux/drivers/dpll/zl3073x/dpll.c

## Purpose
This file maps ZL3073x hardware channels, references, and outputs into Linux DPLL subsystem objects. It implements device-level operations, pin-level operations, pin discovery/registration, ref-sync pair wiring, monitoring-based change detection, and notification delivery.

## Important APIs/Data Structures
The main private types are `struct zl3073x_dpll_pin` and `struct zl3073x_dpll` from `dpll.h`. Important exported functions are `zl3073x_dpll_alloc()`, `zl3073x_dpll_free()`, `zl3073x_dpll_register()`, `zl3073x_dpll_unregister()`, `zl3073x_dpll_init_fine_phase_adjust()`, and `zl3073x_dpll_changes_check()`. The file also defines `zl3073x_dpll_input_pin_ops`, `zl3073x_dpll_output_pin_ops`, and `zl3073x_dpll_device_ops`.

## Control Flow
Registration starts with `zl3073x_dpll_device_register()`, then `zl3073x_dpll_pins_register()` scans all possible logical pins and only registers those currently meaningful for the channel, and finally `zl3073x_dpll_ref_sync_pairs_register()` wires optional ref-sync relationships from firmware metadata. Runtime requests from netlink flow through DPLL core callbacks into this file’s getters/setters for mode, lock state, phase monitor, frequency monitor, input/output frequencies, eSync, phase adjustment, priority, and pin state. Periodic monitoring from `core.c` calls `zl3073x_dpll_changes_check()`, which refreshes lock status, optionally refreshes phase measurements, detects per-pin changes, and sends DPLL/pin change notifications.

## Dependencies
This file depends on cached hardware state maintained by `chan.c`, `ref.c`, `out.c`, and `synth.c`; property synthesis from `prop.c`; common helpers from `core.h`; and the Linux DPLL subsystem APIs. It also uses firmware node helpers for ref-sync pairing lookup.

## Integration Points
`core.c` allocates one `zl3073x_dpll` per hardware channel and calls the exported register/unregister and monitoring helpers. The generic DPLL netlink layer interacts indirectly through Linux DPLL core callbacks, so most user-visible behavior of the device is implemented here.

## Risks
This is the highest-complexity file in the driver. Risks include inconsistent mapping between logical pins and shared hardware outputs, partial state changes when an operation touches multiple DPLLs or both ref and channel state, and subtle behavior differences between AUTO, REFLOCK, HOLDOVER, FREERUN, and NCO hardware modes. Monitoring-based notifications also depend on cached previous values; stale caches or missed updates can suppress user-visible change events.

## Test/Build Signals
Successful DPLL device and pin registration, accurate mode/lock reporting, working pin set operations from netlink, and correct change notifications under periodic monitoring are the main runtime signals. Compile-time coverage is broad because this file binds most other driver components together.
