# Research: sources/linux/drivers/clk/mmp/reset.h

## Purpose
- Declares the MMP reset-controller data structures and the conditional registration API used by the SoC clock setup code.

## Important APIs/Data Structures
- `struct mmp_clk_reset_cell` binds a clock ID to a reset register, bit mask, optional flags, and optional lock.
- `struct mmp_clk_reset_unit` wraps a `reset_controller_dev` and the reset cell array.
- `mmp_clk_reset_register()` is declared as a real function when `CONFIG_RESET_CONTROLLER` is enabled and as a no-op inline otherwise.

## Control Flow
- This header has no executable logic beyond the compile-time stub. The main control implication is that SoC init code can call `mmp_clk_reset_register()` unconditionally.

## Dependencies
- Includes the Linux reset-controller framework header.

## Integration Points
- Shared by `reset.c` and every MMP SoC clock-init file that wants to publish reset lines.

## Risks
- The presence of `MMP_RESET_INVERT` suggests future or intended semantics not implemented in `reset.c`, so callers could assume unsupported behavior.
- When reset-controller support is disabled, registration becomes a silent no-op, which can hide integration gaps.

## Test/Build Signals
- Build signal: compile-time feature gating through `CONFIG_RESET_CONTROLLER`.
- Integration signal: establishes the contract between clock descriptors and reset-provider registration.
