# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dsb_regs.h

## Purpose
`intel_dsb_regs.h` defines the MMIO register addresses and bit fields for Display State Buffer engines.

## Important APIs/data structures
The file defines the per-pipe/per-engine base calculation through `DSBSL_INSTANCE(pipe, id)` and register macros including `DSB_HEAD`, `DSB_TAIL`, `DSB_CTRL`, `DSB_MMIOCTRL`, `DSB_POLLFUNC`, `DSB_STATUS`, `DSB_INTERRUPT`, `DSB_CURRENT_HEAD`, timeout registers, PM control registers, scanline bounds, and `DSB_CHICKEN`. Bit macros describe enable, halt, busy, wait, poll, interrupt, fault, safe-window, dewake, and workaround controls.

## Control flow
There is no executable control flow. `intel_dsb.c` writes `DSB_CTRL`, `DSB_CHICKEN`, interrupt masks/status, head/tail pointers, poll masks, and PM/dewake controls using these definitions.

## Dependencies
The header depends on `intel_display_reg_defs.h` for `_MMIO`, `_MMIO_PORT`-style register and `REG_BIT`/`REG_GENMASK` helpers.

## Integration points
The definitions are the hardware contract between DSB command-buffer code and the display engine. Interrupt handling consumes `DSB_INTERRUPT` status bits, and commit/chaining code programs head/tail and PM control fields.

## Risks
Typographical mismatches in mask names are high risk in register headers because they may compile only when referenced. The `DSB_MMIO_DEAD_CLOCKS_COUNT()` macro references `DSB_MMIO_DEAD_CLOCK_COUNT_MASK`, while the defined mask name is plural, and `DSB_RM_READY_TIMEOUT_VALUE()` references itself rather than the `_MASK` macro. If used, those macros would fail to compile or be semantically wrong.

## Test/build signals
Build coverage for all referenced macros is the primary signal. Runtime DSB tests should monitor busy, interrupt, and error status bits for expected behavior after command submission and fault injection.
