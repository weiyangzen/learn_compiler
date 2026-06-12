# Research: sources/linux/arch/microblaze/kernel/cpu/Makefile

## Purpose
Builds the MicroBlaze CPU support subdirectory and injects compile-time CPU version defines used by the C sources in this folder.

## Important APIs/Data Structures
`obj-y` collects `cache.o`, `cpuinfo.o`, `cpuinfo-pvr-full.o`, `cpuinfo-static.o`, `mb.o`, and `pvr.o`. `ccflags-y` provides `CPU_MAJOR`, `CPU_MINOR`, and `CPU_REV` preprocessor values. `CFLAGS_REMOVE_cache.o = -pg` disables function tracing instrumentation for cache code when `CONFIG_FUNCTION_TRACER` is enabled.

## Control Flow
Kbuild evaluates config guards first, removes `-pg` from `cache.o` when needed, appends CPU version macros, then links the listed objects into the architecture image.

## Dependencies
Depends on Kbuild variables from the architecture make logic and on tracing config symbols.

## Integration Points
Feeds object selection into `arch/microblaze/kernel` linking. The compile-time CPU version defines are consumed by cache and CPU info code.

## Risks
Incorrect `CPU_*` values will skew runtime CPU-version-specific behavior. Tracing `cache.o` would be unsafe enough that the file is explicitly exempted.

## Test/Build Signals
Build signal is the final `obj-y` list and the conditional `-pg` removal for `cache.o`.
