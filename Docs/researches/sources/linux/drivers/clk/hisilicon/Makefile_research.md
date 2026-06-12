# Research: sources/linux/drivers/clk/hisilicon/Makefile

## Purpose
This Makefile wires the HiSilicon common clock directory into Kbuild, selecting both common helper objects and SoC-specific clock/reset implementations.

## Important APIs/Data Structures
- `obj-y += clk.o clkgate-separated.o clkdivider-hi6220.o clk-hisi-phase.o` always builds the common helper layer for this directory.
- Relevant conditional entries add `clk-hi3519.o`, `clk-hi3559a.o`, `clk-hi3620.o`, `clk-hi3660.o`, and `clk-hi3660-stub.o` based on Kconfig symbols.

## Control Flow
- Common helpers are always part of the directory build.
- SoC-specific objects are selected by architecture or `COMMON_CLK_*`/`STUB_CLK_*` config symbols.

## Dependencies
- Depends on the Hisilicon Kconfig file and on helper sources outside this work item such as `clk.o`, `reset.o`, and `clkgate-separated.o`.

## Integration Points
- Encodes the link relationship between shared Hisilicon helper code and each SoC driver.
- Makes the stub clock driver independently selectable from the full Hi3660 clock driver.

## Risks
- Because helper objects are unconditional, API drift in shared headers can affect many SoC drivers at once.
- Bool vs tristate differences across configs matter for built-in vs module linkage.

## Test/Build Signals
- Link success is the main signal: the SoC files depend on common helper implementations compiled by the unconditional `obj-y` list.
- `COMPILE_TEST` on the associated Kconfig entries broadens coverage.
