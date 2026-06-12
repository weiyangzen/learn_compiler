# Research: sources/linux/drivers/zorro/Makefile

## Purpose
Defines Zorro bus object selection and the host-side device-list generation step.

## Important APIs/data structures
Builds `zorro.o`, `zorro-driver.o`, and `zorro-sysfs.o` for `CONFIG_ZORRO`; `proc.o` for `CONFIG_PROC_FS`; and `names.o` for `CONFIG_ZORRO_NAMES`. Declares host program `gen-devlist`, generated `devlist.h`, and the explicit `names.o` dependency.

## Control flow
Kbuild compiles the host generator, runs it on `zorro.ids` to create `devlist.h`, then compiles `names.o` against the generated macros. Clean removes `devlist.h`.

## Dependencies
Depends on Kbuild hostprogs support, `zorro.ids`, and config symbols `CONFIG_ZORRO`, `CONFIG_PROC_FS`, and `CONFIG_ZORRO_NAMES`.

## Integration points
Coordinates the Zorro bus core, driver-core glue, sysfs attributes, procfs interface, and optional names database.

## Risks
Generated header freshness is critical. If `zorro.ids` syntax changes or the host tool fails, `names.o` cannot build. `proc.o` is tied only to procfs, so non-Zorro builds must rely on higher-level directory inclusion to avoid useless compilation.

## Test/build signals
Signals are generated `devlist.h`, host tool success, and correct object inclusion in built-in or module builds.
