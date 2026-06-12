# Research: sources/linux/drivers/sh/clk/Makefile

## Purpose
Builds the legacy SuperH clock framework core and optional CPG helpers.

## Important APIs/Data Structures
Kbuild always includes `core.o` for this directory and includes `cpg.o` when `CONFIG_SH_CLK_CPG` is enabled.

## Control Flow
There is no runtime control flow. Build selection is driven by the parent `drivers/sh/Makefile` and the `CONFIG_SH_CLK_CPG` option.

## Dependencies
Depends on legacy SH clock support being selected by the parent makefile and on `CONFIG_SH_CLK_CPG` for CPG-specific clock types.

## Integration Points
Connects `core.c` and `cpg.c` into one legacy SH clock implementation used by SH platform clock definitions and consumers of `<linux/sh_clk.h>`.

## Risks
`core.o` is unconditional once the directory is entered, so it must provide the base clock API expected by any optional helper. Building this directory alongside common clock would risk duplicate/obsolete clock behavior, which the parent makefile avoids.

## Test/Build Signals
Build with legacy `CONFIG_HAVE_CLK` and without `CONFIG_COMMON_CLK` for `core.o`; enable `CONFIG_SH_CLK_CPG` to cover `cpg.o`.
