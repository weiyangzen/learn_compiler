# Research: sources/gcc/libgomp/config/rtems/affinity-fmt.c

## Purpose
Adapts the generic affinity-formatting implementation to RTEMS by disabling low-value process/hostname queries and routing writes through `write`.

## Important APIs/Data Structures
- Undefines `HAVE_GETPID` and `HAVE_GETHOSTNAME`.
- Redefines `fwrite` to `write(1, ...)`.
- Includes shared `../../affinity-fmt.c`.

## Control Flow
- No standalone runtime logic beyond macro setup; actual formatting logic comes from the included generic source.

## Dependencies
- Includes `libgomp.h`, standard C headers, optional `unistd.h`/`inttypes.h`, optional `<sys/utsname.h>`, and shared `../../affinity-fmt.c`.

## Integration Points
- Ensures RTEMS libgomp can still emit affinity-format output without depending on marginally useful or unavailable libc helpers.

## Risks
- Like the NVPTX variant, the `fwrite` macro ignores stream identity and assumes stdout is acceptable.

## Test/Build Signals
- Build signal is successful generic-source inclusion under RTEMS macros.
- Runtime signal is valid affinity-format output when those diagnostics are used.
