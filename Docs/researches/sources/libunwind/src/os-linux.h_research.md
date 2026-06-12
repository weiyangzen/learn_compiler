# Research: sources/libunwind/src/os-linux.h

## Purpose
- This file exists to provide Linux `/proc/<pid>/maps` parsing helpers used by multiple OS backends.
- It primarily defines declarations, macros, or inline helpers that shape how neighboring translation units compile and interpret machine state.

## Important APIs/Data Structures
- Function surface: `unw_ltoa`, `maps_init`, `skip_whitespace`, `scan_hex`, `scan_dec`, `scan_char`, `scan_string`, `maps_close`.
- Important data structures/types mentioned here: `struct map_iterator`.
- Notable macros/constants: `os_linux_h`.

## Control Flow
- `unw_ltoa` is mostly self-contained and uses for x1, while x1.
- `maps_init` coordinates `memcpy`, `unw_ltoa`, `open`, `getpagesize`, `mmap` and uses if x2.
- `skip_whitespace` is mostly self-contained and uses if x1, while x1.
- `scan_hex` coordinates `skip_whitespace` and uses if x5, while x1.

## Dependencies
- Runtime helper dependencies visible in this file include `memcpy`, `unw_ltoa`, `open`, `getpagesize`, `mmap`, `close`, `skip_whitespace`, `munmap`.

## Integration Points
- Public or externally reachable entry points in this file: `unw_ltoa`, `maps_init`, `skip_whitespace`, `scan_hex`, `scan_dec`, `scan_char`.

## Risks
- The implementation performs raw memory access or mapping, so bad addresses or stale remote state can surface as low-level faults or partial unwinds.

## Test/Build Signals
- Build signal: inclusion from the target backend must succeed without conflicting declarations or stale layout macros.

