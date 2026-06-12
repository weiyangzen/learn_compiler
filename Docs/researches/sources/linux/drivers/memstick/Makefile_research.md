# Research: sources/linux/drivers/memstick/Makefile

## Purpose
This Makefile connects the top-level MemoryStick Kconfig symbols to the core and host driver build directories.

## Important APIs and Data Structures
- `subdir-ccflags-$(CONFIG_MEMSTICK_DEBUG) := -DDEBUG` enables debug compilation for all MemoryStick subdirectories when configured.
- `obj-$(CONFIG_MEMSTICK) += core/` descends into the core build.
- `obj-$(CONFIG_MEMSTICK) += host/` descends into host adapter drivers.

## Control Flow
During kernel build, kbuild evaluates `CONFIG_MEMSTICK`. If enabled as built-in or module, both `core/` and `host/` are included. If debug is enabled, `-DDEBUG` is applied to subdirectory compilation.

## Dependencies
- Depends on the `MEMSTICK` and `MEMSTICK_DEBUG` symbols from `drivers/memstick/Kconfig`.
- Depends on subordinate Makefiles in `core/` and `host/`.

## Integration Points
- Core object selection is handled by `drivers/memstick/core/Makefile`.
- Host adapter object selection is handled by `drivers/memstick/host/Makefile`.
- Debug flag propagation affects both core and host sources.

## Risks
- Both core and host directories are gated by the same top-level symbol; a broken core build can block host builds.
- Debug flag propagation can change logging or assertions across all MemoryStick drivers.
- The file assumes the subordinate directories exist and provide their own object selection.

## Test and Build Signals
- Build with `CONFIG_MEMSTICK=y` should visit both `core/` and `host/`.
- Build with `CONFIG_MEMSTICK=m` should produce module-capable objects according to subordinate Makefiles.
- Build with `CONFIG_MEMSTICK_DEBUG=y` should compile MemoryStick sources with `DEBUG` defined.
