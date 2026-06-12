# Research: sources/linux/arch/nios2/boot/dts/Makefile

## Purpose
Defines build composition for `sources/linux/arch/nios2/boot/dts/Makefile` by selecting objects, subdirectories, tool targets, or architecture-specific flags that decide which code is compiled and how artifacts are produced.

## Important APIs/Data Structures
- `dtb-y` = `$(addsuffix .dtb, $(CONFIG_BUILTIN_DTB_NAME))`
- `dtb-$(CONFIG_OF_ALL_DTBS)` = `$(patsubst $(src)/%.dts,%.dtb, $(wildcard $(src)/*.dts))`

## Control Flow
- Visible rule edges: `dtb-y` <- `= $(addsuffix .dtb, $(CONFIG_BUILTIN_DTB_NAME))`.

## Dependencies
- Build-time dependencies are gated by: `CONFIG_BUILTIN_DTB_NAME`, `CONFIG_OF_ALL_DTBS`.

## Integration Points
- Integration happens through Kbuild variable assignments in this file.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- Small metadata mistakes here can remove whole objects from the build or select incompatible feature combinations without obvious local errors.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
