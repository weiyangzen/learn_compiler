# Research: sources/linux/arch/arm/mach-omap2/cm-regbits-24xx.h

## Purpose
This header defines OMAP24xx CM register bit positions and masks. It centralizes low-level field descriptions used by CM implementation files when they interpret idle state, autoidle, clock source, and PLL control registers.

## Important APIs/Data Structures
There are no functions or structs. The important API surface is the macro set: idle status shifts like `OMAP24XX_ST_MAILBOXES_SHIFT`, autoidle masks like `OMAP24XX_AUTOSTATE_DSS_MASK`, PLL control fields like `OMAP24XX_AUTO_DPLL_MASK`, and policy values such as `OMAP24XX_CLKSTCTRL_DISABLE_AUTO` and `OMAP24XX_CLKSTCTRL_ENABLE_AUTO`.

## Control Flow
There is no executable control flow. Consumers include the header, combine these macros with register reads and writes, and derive policy from the encoded bit definitions.

## Dependencies
The header is standalone apart from the preprocessor. It is typically paired with CM register-offset headers such as `cm2xxx.h` and consumed by implementation files like `cm2xxx.c`.

## Integration Points
`cm2xxx.c` uses the autoidle and `CLKSTCTRL` definitions directly when programming DPLLs and clockdomain policy. Any OMAP24xx CM logic that decodes IDLEST fields or module-enable bits depends on these macros being consistent with the hardware manual.

## Risks
Because the header is pure definitions, the main risk is semantic drift: a wrong shift or mask silently corrupts register programming elsewhere. Reused names with SoC-specific differences also make copy/paste mistakes likely if adjacent OMAP2/3 headers are edited without care.

## Test/Build Signals
There are no runtime checks in this file. Build health is indicated by successful preprocessing and compilation of dependent CM code. Runtime confidence comes indirectly from correct OMAP24xx clock and idle behavior.
