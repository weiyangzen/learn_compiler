# Research: sources/linux/arch/arm/mach-omap2/sleep24xx.S

## Purpose
This assembly file implements the OMAP24xx CPU suspend path placed in SRAM, including entry to low-power mode, SDRC self-refresh handling, and resume sequencing.

## Important APIs/data structures
- `ENTRY(omap24xx_cpu_suspend)` is the suspend routine.
- `ENTRY(omap24xx_cpu_suspend_sz)` exposes the code-size symbol used when copying the routine into SRAM.
- It references SDRC and OMAP24xx address constants such as `A_SDRC0_V` and `OMAP24XX_CM_CLKEN_PLL`-related state.

## Control flow
`omap24xx_cpu_suspend` saves minimal state, issues the low-power entry sequence, waits for resume, ensures DPLL is back on before removing DDR from self-refresh, waits for clock lock completion, and returns to the caller. The code is small and linear, with explicit spin loops for PLL/clock readiness.

## Dependencies
- Includes `linux/linkage.h`, `asm/assembler.h`, `omap24xx.h`, and `sdrc.h`.
- Assumes SDRC register definitions and OMAP24xx base addresses are correct.

## Integration points
- Higher-level PM code must copy and call this routine from SRAM during suspend.
- SDRC configuration from `sdrc.c`/`sdrc.h` must already be in place for the self-refresh transition to succeed.

## Risks
- Assembly suspend code is hardware-critical and has no defensive checks beyond polling loops.
- Executing from the wrong memory region or before clocks/SDRC are prepared would fail catastrophically.

## Test/build signals
- Build signal is successful assembly and export of the suspend entry and size symbols.
- Runtime signal is a complete suspend/resume cycle on OMAP24xx with DDR returning cleanly from self-refresh.
