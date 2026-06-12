# Research: sources/linux/arch/powerpc/platforms/44x/fsp2.h

## Purpose
Register-definition header for the FSP-2 board support code. It centralizes DCR offsets and bit constants for CMU, PLB bridges, L2 controller, DDR controller, and chip-watch/error registers.

## Important APIs/Data Structures
- DCR base/offset macros for PLB4/PLB6 bridges, DDR34 controller, and chip-watch (`DCRN_*`).
- L2 register offsets like `L2MCK`, `L2INTEN`, `L2LOG0`, `L2PLBSTAT0`.
- Error-control constants such as `DDR34_SCRUB_CNTL_*`, `CW_MCER0_MEM_CE`, and CMU register names.

## Control Flow
- No runtime logic.
- Supplies symbolic addresses consumed heavily by `fsp2.c` for diagnostics and interrupt setup.

## Dependencies
- Used alongside DCR accessor macros and FSP2 machine code.

## Integration Points
- Makes the FSP2 board file readable enough to dump and configure many hardware blocks without embedding raw constants inline.

## Risks
- Header correctness is critical: a wrong DCR constant would make fatal-diagnostics code read or write the wrong hardware.
- Several values are board- or SoC-specific and not reusable outside FSP2.

## Test/Build Signals
- Build signal is successful inclusion by `fsp2.c`.
- Runtime signal is coherent diagnostic output from fatal handlers and successful error-source enablement.
