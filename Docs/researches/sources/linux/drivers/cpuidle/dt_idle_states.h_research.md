# Research: sources/linux/drivers/cpuidle/dt_idle_states.h

## Purpose
Declares the generic DT idle-state parser entry point for cpuidle drivers.

## Important APIs/Data Structures
- `dt_init_idle_driver(struct cpuidle_driver *drv, const struct of_device_id *matches, unsigned int start_idx)`

## Control Flow
No runtime logic here; it is a small interface header.

## Dependencies
Depends on `struct cpuidle_driver` and `struct of_device_id` definitions from the headers included by users of this file.

## Integration Points
Included by cpuidle drivers that describe deeper states in device tree, such as the RISC-V SBI implementation in this subset.

## Risks
The interface is minimal, so most risk is caller misuse: incorrect match tables or bad `start_idx` values are handled in the implementation file, not here.

## Test/Build Signals
Compile-time integration only. A successful build confirms call sites see the same prototype as the implementation.
