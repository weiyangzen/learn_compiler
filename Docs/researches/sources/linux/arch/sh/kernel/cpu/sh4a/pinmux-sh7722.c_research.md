# Research: sources/linux/arch/sh/kernel/cpu/sh4a/pinmux-sh7722.c

## Purpose
Registers the SH7722 pin function controller block with the SH PFC subsystem so board code and peripheral drivers can claim multiplexed pins through the shared pinmux layer.

## Important APIs/Data Structures
- `sh7722_pfc_resources[]` declares the MMIO window `0xa4050100-0xa405018f` for the PFC register block.
- `plat_pinmux_setup()` is the sole entry point and calls `sh_pfc_register("pfc-sh7722", ...)`.

## Control Flow
`arch_initcall(plat_pinmux_setup)` runs after core init and hands the resource table plus the SoC identifier string to the PFC framework. There is no additional policy or pin description in this file; it is only a registration stub.

## Dependencies
Depends on `<cpu/pfc.h>` for `sh_pfc_register()` and on the generic resource definitions from `<linux/ioport.h>`. The actual mux tables live elsewhere in the PFC subsystem.

## Integration Points
Connects SH7722 platform boot to the generic SH PFC driver named `pfc-sh7722`. Any later pinctrl or GPIO consumer on SH7722 requires this early registration to succeed.

## Risks
The file hard-codes one register window and one driver name. If either diverges from the real hardware or the matching PFC implementation, pinmux setup fails at runtime with little local fallback.

## Test/Build Signals
Build signal is successful linkage of the SH PFC subsystem with SH7722 support. Runtime validation is the `arch_initcall` returning success and downstream pinmux-dependent devices probing normally.
