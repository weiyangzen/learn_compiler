# Research: sources/linux/drivers/clk/ux500/Makefile

## Purpose
This Makefile assembles the Ux500 clock subsystem from reusable clock type implementations, reset support, DT clock definitions, and the ABX500 companion PMIC clock driver.

## Important APIs/Data Structures
- `obj-y += clk-prcc.o`, `clk-prcmu.o`, `clk-sysctrl.o` build the core clock provider implementations.
- `obj-y += reset-prcc.o` adds PRCC reset controller support.
- `obj-y += u8500_of_clk.o` adds the DT-time clock tree construction for U8500.
- `obj-y += abx500-clk.o` builds PMIC-side clocks.

## Control Flow
- Kbuild always compiles these objects when the enclosing Ux500 clock directory is enabled.
- Link order groups low-level clock helpers before the top-level DT registration file.

## Dependencies
- Depends on the Linux Kbuild system and the source files listed here.
- Implicitly depends on common clock framework, PRCMU, AB8500 sysctrl, and reset framework support implemented in those objects.

## Integration Points
- `u8500_of_clk.o` is the bridge from DT nodes into the reusable helpers built earlier in the file.
- `abx500-clk.o` integrates PMIC clocks with the same common clock framework but through a platform driver rather than `CLK_OF_DECLARE`.

## Risks
- There is no per-object config guard here; gating must happen at a higher-level Kconfig or directory inclusion layer.
- Link-time failures surface if any listed file starts depending on an unselected subsystem.

## Test/Build Signals
- The build signal is simple presence in `obj-y`; if this directory is entered, all listed objects are expected to compile.
- No unit tests are defined here.
