# Research: sources/linux/tools/bootconfig/include/linux/bootconfig.h

## Purpose
This header adapts the kernel bootconfig API for the userspace `tools/bootconfig` build. It supplies small libc-backed compatibility helpers and then includes the real shared `include/linux/bootconfig.h`.

## Important APIs/Data Structures
The header defines `fallthrough`, `WARN_ON(cond)`, `unlikely(cond)`, `skip_spaces()`, `strim()`, `__init`, and `__initdata`. `skip_spaces()` advances over `isspace()` characters. `strim()` trims trailing whitespace and returns the first non-space character.

## Control Flow
The local helpers are inline or macro-only. After defining compatibility names, the header includes `../../../../include/linux/bootconfig.h`, exposing the bootconfig parser types and functions used by `main.c`.

## Dependencies
It depends on libc headers `stdio.h`, `stdlib.h`, `stdint.h`, `stdbool.h`, `ctype.h`, `errno.h`, and `string.h`. It also depends on the relative location of the real kernel bootconfig header from the tools directory.

## Integration Points
`sources/linux/tools/bootconfig/main.c` includes this as `<linux/bootconfig.h>`. The local include path in the Makefile ensures this shim is found before generic system headers.

## Risks
The shim must stay compatible with expectations from the shared kernel header. `WARN_ON()` prints to stdout rather than kernel logs, which is acceptable for a tool but can affect command output if an internal warning fires. Relative include depth is layout-sensitive.

## Test/Build Signals
Successful compilation of `main.c` and `lib/bootconfig.c` through the tools Makefile is the primary signal. Parser tests in `test-bootconfig.sh` exercise the included API and these compatibility helpers indirectly.
