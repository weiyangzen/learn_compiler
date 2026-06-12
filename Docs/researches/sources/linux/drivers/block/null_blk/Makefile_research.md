# Research: sources/linux/drivers/block/null_blk/Makefile

## Purpose
`null_blk/Makefile` defines how the null block driver is built, including conditional inclusion of tracing and zoned-device support objects.

## Important APIs/data structures
- `ccflags-y += -I$(src)` adds the source directory to include search paths so local trace headers resolve correctly.
- `obj-$(CONFIG_BLK_DEV_NULL_BLK) += null_blk.o` defines the top-level composite object for the driver.
- `null_blk-objs := main.o` makes `main.c` the mandatory implementation unit.
- `null_blk-$(CONFIG_TRACING) += trace.o` under `ifeq ($(CONFIG_BLK_DEV_ZONED), y)` ties tracing support to both zoned support and tracing being enabled.
- `null_blk-$(CONFIG_BLK_DEV_ZONED) += zoned.o` conditionally includes zoned-device logic.

## Control flow
- There is no runtime logic; this file controls which translation units become part of `null_blk.o`.
- The baseline build always includes `main.o` when `CONFIG_BLK_DEV_NULL_BLK` is enabled.
- Zoned support adds `zoned.o`; zoned plus tracing adds `trace.o`.

## Dependencies
- Depends on Kbuild variables `CONFIG_BLK_DEV_NULL_BLK`, `CONFIG_BLK_DEV_ZONED`, and `CONFIG_TRACING`.
- Assumes a local `trace.h` include path, hence the extra `ccflags-y`.

## Integration points
- Directly reflects the feature split seen in `main.c`, `null_blk.h`, `trace.c`, and `trace.h`.
- Connects Kconfig selections to the actual object list presented to the kernel build.

## Risks
- The conditional `trace.o` inclusion only when `CONFIG_BLK_DEV_ZONED=y` means tracepoint helpers are specifically for zoned features; moving trace usage outside that scope would require Makefile changes.
- Removing `-I$(src)` would likely break the trace header inclusion model that relies on local relative include paths.

## Test/build signals
- Build signal is successful construction of `null_blk.o` with the expected object composition for the chosen config.
- A zoned-enabled build should include `zoned.o`, and a zoned-plus-tracing build should also include `trace.o`.
- There are no runtime signals beyond the features compiled into the resulting module.
