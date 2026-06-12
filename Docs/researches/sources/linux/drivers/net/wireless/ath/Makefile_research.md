# Research: sources/linux/drivers/net/wireless/ath/Makefile

## Purpose
This Makefile routes selected ath-family wireless drivers into the kernel build and defines the `ath.o` common support object composition.

## Important APIs/Data Structures
- `obj-$(CONFIG_ATH5K)`, `obj-$(CONFIG_AR5523)`, `obj-$(CONFIG_ATH10K)`, and related lines include subdirectories for enabled drivers.
- `obj-$(CONFIG_ATH_COMMON) += ath.o` builds shared common support.
- `ath-objs` combines common objects: `main.o`, `regd.o`, `hw.o`, `key.o`, `dfs_pattern_detector.o`, and `dfs_pri_detector.o`.
- Conditional objects add `debug.o` for `CONFIG_ATH_DEBUG` and `trace.o` for `CONFIG_ATH_TRACEPOINTS`.
- `CFLAGS_trace.o := -I$(src)` makes local trace headers visible to the tracing build.

## Control Flow
There is no runtime flow. Kbuild evaluates selected config symbols, descends into enabled subdirectories, and links common ath support when `ATH_COMMON` is selected.

## Dependencies
- Depends on symbols defined in `ath/Kconfig` and per-driver Kconfig files.
- Trace object compilation depends on local include path setup for generated or local trace definitions.

## Integration Points
- Per-driver directories provide their own Makefiles.
- Common `ath.o` is used by drivers that select `ATH_COMMON`, including the listed `ar5523` and `ath10k` configurations.
- The object list wires common regulatory, key-cache, hardware helper, DFS detector, debug, and trace code into one module/object.

## Risks
- A Kconfig symbol without a matching Makefile line will configure but not build the driver.
- Adding trace code without the local include flag can break tracepoint compilation.
- Common object changes affect multiple ath drivers because `ath.o` is shared.

## Test/Build Signals
- Build with `CONFIG_ATH_COMMON`, `CONFIG_AR5523`, and `CONFIG_ATH10K` enabled to validate directory recursion and shared object linkage.
- Debug and trace configurations should be built separately to validate conditional object inclusion.
