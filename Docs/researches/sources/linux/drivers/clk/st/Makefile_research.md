# Research: sources/linux/drivers/clk/st/Makefile

## Purpose
This Makefile selects which ST clock driver objects are built in the `drivers/clk/st` directory.

## Important APIs/Data Structures
The file uses standard kbuild `obj-y` aggregation. It names four compilation units: `clkgen-mux.o`, `clkgen-pll.o`, `clkgen-fsyn.o`, and `clk-flexgen.o`.

## Control Flow
There is no runtime control flow. During build, kbuild always includes these objects whenever the directory itself is entered by the parent Makefile.

## Dependencies
Its direct dependency is the Linux kbuild system. Its practical dependencies are the four C sources in the same directory.

## Integration Points
This file is the build-time integration point tying the ST clockgen implementation files into the kernel image. If an object is omitted here, its `CLK_OF_DECLARE()` setup code will never be linked.

## Risks
Because it uses unconditional `obj-y`, any broken source in this directory breaks the whole directory build. Renaming or splitting a source file without updating this list causes link or missing-feature failures.

## Test/Build Signals
The main signal is whether the four object files are produced and linked when the parent clock subsystem enables this directory. Build regressions here appear as missing symbols or missing early clock-provider registration.
