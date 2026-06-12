# Research: sources/linux/arch/arm/mach-omap1/sram.S

## Purpose
Provides the SRAM-executed routine that reprograms OMAP1 clocking registers safely while clocks are being changed.

## Important APIs/data structures
- `omap1_sram_reprogram_clock`: assembly routine taking DPLL and CKCTL values.
- `omap1_sram_reprogram_clock_sz`: exported size symbol for copy-to-SRAM code.

## Control flow
The routine saves registers, constructs MMIO addresses for `DPLL_CTL` and `ARM_CKCTL`, optionally forces DPLL bypass before changing clocks if lock mode is requested, writes the new CKCTL and DPLL values, waits for clocks to settle in a decrementing delay loop, then polls the DPLL lock bit when lock mode is expected before restoring registers and returning.

## Dependencies
Uses OMAP1 address macros and register names from included headers. It is intended to be copied into SRAM by `sram-init.c` and called through the wrapper in `sram.h`.

## Integration points
Supports clock/PRCM code that must change PLL/clock tree parameters without executing from potentially unstable memory timing. The size symbol is required by `omap_sram_push()`.

## Risks
This is bare-metal timing code with hardcoded delays and direct lock polling. Any disagreement between caller argument ordering, symbol sizing, or hardware semantics can destabilize the system clock tree immediately.

## Test/build signals
Successful linkage of the symbol pair is the first signal. Runtime validation is indirect through successful clock-rate changes without hangs. There are no explicit diagnostics in the routine itself.
