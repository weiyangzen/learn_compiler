# Research: sources/linux/drivers/clk/sprd/Makefile

## Purpose
This Makefile assembles the Spreadtrum clock subsystem into buildable kernel objects. It defines which reusable primitives form `clk-sprd.o` and which SoC-specific top-level drivers are emitted as separate objects.

## Important APIs/Data Structures
The relevant build structures are the standard kbuild variables `obj-*`, `clk-sprd-y`, and symbol-conditioned object entries. `clk-sprd.o` is a composite object made from `common.o`, `gate.o`, `mux.o`, `div.o`, `composite.o`, and `pll.o`.

## Control Flow
When `CONFIG_SPRD_COMMON_CLK` is enabled, kbuild produces `clk-sprd.o` from the six reusable source files. Independently, `CONFIG_SPRD_SC9860_CLK`, `CONFIG_SPRD_SC9863A_CLK`, and `CONFIG_SPRD_UMS512_CLK` each enable their own SoC driver object. The SoC objects are therefore linked against the shared helpers rather than duplicating the implementation.

## Dependencies
This file depends on the symbol definitions from the local Kconfig and on kbuild’s composite-object semantics. Runtime dependencies are indirect: the selected objects rely on the common clock framework, regmap, and platform driver infrastructure declared in the C sources.

## Integration Points
The Makefile is the bridge between Kconfig symbols and compiled code. It explicitly documents the architectural split between reusable infrastructure (`clk-sprd.o`) and hardware-description drivers (`sc9860-clk.o`, `sc9863a-clk.o`, `ums512-clk.o`).

## Risks
Adding a new helper source and forgetting to extend `clk-sprd-y` would compile the headers but fail at link time or remove functionality unexpectedly. Similarly, a new SoC driver can exist in source form but never build if its `obj-$(CONFIG_...)` line is omitted. The current layout also means ABI assumptions between helper objects and SoC objects must stay aligned across all enabled configurations.

## Test/Build Signals
The strongest signal is successful object composition and linkage under different Kconfig combinations. Incremental build failures here usually surface as missing symbols from helper objects or missing SoC object entries rather than runtime issues.
