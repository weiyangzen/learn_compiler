# Research: sources/linux/arch/sh/kernel/cpu/sh4a/pinmux-sh7723.c

## Purpose
Registers the SH7723 pin function controller resource range with the SH PFC subsystem so SoC pin multiplexing can be managed by the shared `pfc-sh7723` implementation.

## Important APIs/Data Structures
- `sh7723_pfc_resources[]` exposes the `0xa4050100-0xa405016f` PFC MMIO range.
- `plat_pinmux_setup()` forwards that range and the `"pfc-sh7723"` identifier to `sh_pfc_register()`.

## Control Flow
The file executes only once during boot via `arch_initcall(plat_pinmux_setup)`. If registration succeeds, the generic PFC layer owns the register block and later device setup can request mux states through it.

## Dependencies
Uses the common SH PFC registration interface from `<cpu/pfc.h>` and standard kernel resource descriptors.

## Integration Points
Integrates platform bring-up with the `pfc-sh7723` driver instance. It is the architecture-level bridge between the SoC setup code and the reusable pin controller implementation.

## Risks
There is no retry or fallback behavior; a wrong resource size or mismatched driver name breaks all later pinmux-dependent peripherals. Because the file contains no pin definitions itself, debugging depends on the external PFC implementation.

## Test/Build Signals
Build signal is successful SH7723 PFC registration support. Runtime signal is a clean `arch_initcall` and successful probe of devices that depend on alternate pin functions.
