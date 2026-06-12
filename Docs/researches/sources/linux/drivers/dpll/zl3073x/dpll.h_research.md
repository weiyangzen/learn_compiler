# Research: sources/linux/drivers/dpll/zl3073x/dpll.h

## Purpose
This header defines the per-channel wrapper object used to expose each ZL3073x hardware DPLL as a Linux DPLL device and declares the exported lifecycle and monitoring functions implemented in `dpll.c`.

## Important APIs/Data Structures
The main type is `struct zl3073x_dpll`, which stores list linkage, back-pointer to `zl3073x_dev`, channel ID, monitor feature flags, callback table storage, the registered `dpll_device`, tracker state, cached lock status, pin list, and deferred change notification work. The exported APIs are allocation, free, register, unregister, initial fine-phase adjustment, and periodic change checking.

## Control Flow
The header itself has no dynamic logic, but it defines the state that `core.c` manages over the lifetime of a channel wrapper: allocate during probe, register during device start, use for monitoring, then unregister and free on stop/remove.

## Dependencies
It depends on `<linux/dpll.h>` and on `core.h` because the wrapper is tightly coupled to cached device state and common helpers.

## Integration Points
`core.c` is the main consumer. `devlink.c` indirectly relies on this object because reload and flash operations stop and restart all registered wrappers.

## Risks
The cached `lock_status`, `phase_monitor`, and `freq_monitor` fields directly affect notification behavior and user-visible feature state, so any lifecycle mistake here shows up as stale or incorrect DPLL state.

## Test/Build Signals
Compile success across `core.c` and `dpll.c` is basic validation. Runtime signals include expected wrapper allocation per supported channel count and clean teardown without lingering registered devices or work items.
