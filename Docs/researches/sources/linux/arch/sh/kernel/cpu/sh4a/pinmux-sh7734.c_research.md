# Research: sources/linux/arch/sh/kernel/cpu/sh4a/pinmux-sh7734.c

## Purpose
Registers both the SH7734 PFC register block and its companion GPIO register range with the SH pin function controller framework.

## Important APIs/Data Structures
- `sh7734_pfc_resources[]` contains two resources: the PFC block at `0xFFFC0000-0xFFFC011C` and the GPIO block at `0xFFC40000-0xFFC4502B`.
- `plat_pinmux_setup()` invokes `sh_pfc_register("pfc-sh7734", ...)`.

## Control Flow
During `arch_initcall`, the file passes both register windows into the generic PFC layer. This is slightly richer than the smaller SH77xx pinmux stubs because GPIO and PFC share one registration path here.

## Dependencies
Depends on the generic SH PFC interface in `<cpu/pfc.h>`. The rest of the GPIO/pinctrl logic is external to this file.

## Integration Points
Bridges SH7734 platform boot with the `pfc-sh7734` implementation, giving that driver access to both mux and GPIO register spaces required for pin ownership and mode selection.

## Risks
The broader resource coverage means a wrong size or base address can affect both pinmux and GPIO behavior. The file still has no local validation beyond `sh_pfc_register()` returning status.

## Test/Build Signals
Build signal is successful inclusion of SH7734 PFC support. Runtime signals are successful PFC registration and working GPIO/pinmux consumers on SH7734 boards.
