# Research: sources/linux/arch/microblaze/lib/Makefile

## Purpose
Builds MicroBlaze-specific libc-like helpers and libgcc-style arithmetic routines.

## Important APIs/Data Structures
`lib-y` always includes `memset.o` and `uaccess_old.o`, then chooses either `fastcopy.o` or the C `memcpy.o`/`memmove.o` pair depending on `CONFIG_OPT_LIB_ASM`. `obj-y` adds arithmetic helpers such as `ashldi3.o`, `divsi3.o`, `muldi3.o`, and `udivsi3.o`. Tracing instrumentation is removed from three shift-helper objects when function tracing is enabled.

## Control Flow
Kbuild evaluates the tracing guard, selects the optimized assembly copy implementation when configured, appends always-built helpers, and links the libgcc replacement objects into the architecture image.

## Dependencies
Depends on Kbuild config symbols and the source files in this directory.

## Integration Points
Feeds both the architecture library archive (`lib-y`) and always-linked arithmetic helper objects (`obj-y`). Several symbols are later exported in `microblaze_ksyms.c`.

## Risks
Changing the `CONFIG_OPT_LIB_ASM` path changes core memory-copy semantics and performance. Tracing the helper routines would be unsafe enough that selected files explicitly drop `-pg`.

## Test/Build Signals
Build signal is the final `lib-y`/`obj-y` composition and the conditional `CFLAGS_REMOVE_*` entries.
