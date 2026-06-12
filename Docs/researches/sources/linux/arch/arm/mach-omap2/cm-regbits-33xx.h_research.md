# Research: sources/linux/arch/arm/mach-omap2/cm-regbits-33xx.h

## Purpose
This auto-generated header defines AM33xx CM register bitfields. It supplies masks, shifts, and field widths for module mode, clockdomain transition control, DPLL configuration, clock output selection, and optional debug clocks.

## Important APIs/Data Structures
The interface is entirely macro-based. Key groups include `AM33XX_IDLEST_MASK` and `AM33XX_MODULEMODE_MASK` for module state control, `AM33XX_CLKTRCTRL_MASK` for clockdomain policy, DPLL-related fields like `AM33XX_DPLL_EN_MASK` and `AM33XX_DPLL_MULT_MASK`, and assorted clock-selection definitions such as `AM33XX_CLKSEL_GFX_FCLK_MASK`.

## Control Flow
No direct control flow exists here. Implementation files read CM registers, apply these masks and shifts, and then decide whether modules are functional, disabled, or transitioning.

## Dependencies
The header is self-contained and is typically consumed by `cm33xx.h` and `cm33xx.c`. It complements register-address macros rather than replacing them.

## Integration Points
`cm33xx.c` uses the `IDLEST`, `MODULEMODE`, and `CLKTRCTRL` fields directly to implement AM33xx module enable/disable and clockdomain idle transitions. Other clock framework code can use the DPLL and clock-output field definitions when programming AM33xx PRCM blocks.

## Risks
Bad field widths or masks would corrupt all AM33xx CM accesses that depend on them. Since the file is generated, local edits risk diverging from the generation source and from the TRM. The wide mix of field types also increases the chance of consumers accidentally using a width macro where a mask is expected.

## Test/Build Signals
The file has no runtime logic. Successful compilation of `cm33xx.c` and related AM33xx clock code is the immediate build signal. Runtime verification comes from correct module enable, idle detection, and DPLL programming on AM33xx hardware.
