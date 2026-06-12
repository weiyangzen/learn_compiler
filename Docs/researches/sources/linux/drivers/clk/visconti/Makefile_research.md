# Research: sources/linux/drivers/clk/visconti/Makefile

## Purpose
This Makefile builds the shared Visconti clock/reset infrastructure plus the TMPV770x-specific PLL and clock-controller descriptions.

## Important APIs/Data Structures
- `obj-y += clkc.o pll.o reset.o` adds reusable infrastructure.
- `obj-y += pll-tmpv770x.o clkc-tmpv770x.o` adds TMPV770x-specific registration and tables.

## Control Flow
- Kbuild links the common infrastructure before the SoC-specific files that consume it.

## Dependencies
- Depends on the enclosing Visconti Kconfig selection.

## Integration Points
- `clkc-tmpv770x.o` and `pll-tmpv770x.o` depend on helpers built from the common objects listed first.

## Risks
- There are no per-file guards inside the directory, so the parent config must ensure all required subsystems are enabled.

## Test/Build Signals
- Build success is the only signal here; no tests are declared.
