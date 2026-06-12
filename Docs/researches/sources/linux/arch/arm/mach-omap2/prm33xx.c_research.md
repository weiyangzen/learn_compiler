# Research: sources/linux/arch/arm/mach-omap2/prm33xx.c

## Purpose
This file implements the AM33xx PRM backend: direct PRM instance access, hard-reset sequencing, AM33xx-specific powerdomain operations, global software reset, and save/restore of PRM-backed powerdomain context.

## Important APIs/data structures
- Raw accessors: `am33xx_prm_read_reg()`, `am33xx_prm_write_reg()`, and `am33xx_prm_rmw_reg_bits()`.
- Powerdomain ops are exported through `am33xx_pwrdm_operations`.
- `am33xx_prm_ll_data` registers reset and low-level callbacks with the common PRM layer.
- `am33xx_check_vcvp()` explicitly reports absence of VC/VP hardware.

## Control flow
`am33xx_prm_init()` registers `am33xx_prm_ll_data` at boot. Runtime callers then reach this backend through generic PRM wrappers. Powerdomain code uses `am33xx_pwrdm_operations` to program state, clear previous-state bits, wait for transitions, and save/restore context around deep low-power states. Global reset is performed by setting the cold-reset bit in the device PRM reset-control register.

## Dependencies
- Depends on `powerdomain.h`, `prm33xx.h`, and `prm-regbits-33xx.h`.
- Uses `prm_base` from the common PRM layer.

## Integration points
- `prm_common.c` dispatches reset and hard-reset requests into this backend once registered.
- AM33xx suspend code can depend on the powerdomain save/restore callbacks and transition logic.

## Risks
- Context save/restore only handles powerdomain control state and depends on `powerdomain` descriptors exposing valid masks.
- Transition waiting is polling-based with fixed bailout values.
- `am33xx_check_vcvp()` returning false means generic voltage-path users must tolerate a platform without VC/VP support.

## Test/build signals
- Compile-time signal through successful registration and powerdomain ops linkage.
- Runtime signal through AM33xx reset behavior, suspend/resume context retention, and correct PM state transitions.
