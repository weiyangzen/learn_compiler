# Research: sources/linux/drivers/interconnect/Makefile

## Purpose
This Makefile composes the Linux interconnect subsystem objects and provider subdirectories based on Kconfig selections.

## Important APIs/Data Structures
- `CFLAGS_core.o := -I$(src)` adds the local directory to include search paths for `core.o`.
- `icc-core-objs := core.o bulk.o debugfs-client.o` builds the generic interconnect core aggregate object.
- `obj-$(CONFIG_INTERCONNECT)` selects `icc-core.o`.
- Provider directories `imx/`, `mediatek/`, `qcom/`, and `samsung/` are selected by their corresponding Kconfig symbols.
- `icc-clk.o` and `icc-kunit.o` are selected by `CONFIG_INTERCONNECT_CLK` and `CONFIG_INTERCONNECT_KUNIT_TEST`.

## Control Flow
There is no runtime control flow. The file controls build-time object aggregation and directory descent for the interconnect subsystem.

## Dependencies
The Makefile is driven entirely by Kconfig symbols from `drivers/interconnect/Kconfig` and provider Kconfig files. The local include path supports source-local headers used by the core.

## Integration Points
It ties the generic framework, provider implementations, clock wrapper, and KUnit tests into the kernel build. The `icc-core.o` aggregate is the main build product for the framework when `CONFIG_INTERCONNECT` is enabled.

## Risks
Provider directory objects are only built when both the top-level framework and provider symbols are selected through Kconfig. Missing objects in `icc-core-objs` would remove shared functionality such as bulk APIs or debugfs client support from the aggregate.

## Test/Build Signals
Build with `CONFIG_INTERCONNECT=y/m` to confirm `icc-core.o` links from `core.o`, `bulk.o`, and `debugfs-client.o`. Additional matrix coverage should enable each provider directory, `CONFIG_INTERCONNECT_CLK`, and `CONFIG_INTERCONNECT_KUNIT_TEST`.
