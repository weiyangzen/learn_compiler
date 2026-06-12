# Research: sources/linux/drivers/net/wireless/ti/wl18xx/Makefile

## Purpose
Defines the object composition for the wl18xx lower-driver module and connects it to `CONFIG_WL18XX`.

## Important APIs and Data Structures
- `wl18xx-objs` lists module objects: `main.o`, `acx.o`, `tx.o`, `io.o`, `debugfs.o`, `scan.o`, `cmd.o`, and `event.o`.
- `obj-$(CONFIG_WL18XX) += wl18xx.o` emits the module when enabled.

## Control Flow
Kbuild links the listed object files into `wl18xx.o` when `CONFIG_WL18XX` is set. There is no runtime control flow in this file.

## Dependencies
- Depends on Kbuild variables and the `CONFIG_WL18XX` symbol from `Kconfig`.
- The listed objects depend on wlcore headers and exported wlcore symbols.

## Integration Points
This file controls which source files participate in the wl18xx module. It must include every implementation referenced by `wl18xx_ops`, debugfs registration, scan/cmd/event callbacks, and ACX helpers.

## Risks
- Omitting an object with referenced symbols causes link failures.
- Adding objects here without Kconfig dependencies can expose missing optional subsystem dependencies.

## Test/Build Signals
- Kernel module build should produce `wl18xx.o`/`wl18xx.ko` with all listed source files compiled.
- Link failures are the primary signal for stale object lists.
