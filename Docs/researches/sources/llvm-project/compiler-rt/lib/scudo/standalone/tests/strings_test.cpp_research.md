# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/strings_test.cpp

## Purpose
This file tests Scudo's `ScopedString` formatting and capacity behavior, including custom format specifiers, numeric append overloads, padding, precision, overflow-adjacent appends, and allocation failure while growing.

## Important APIs/Data Structures
The primary type is `scudo::ScopedString`, using `append`, `reserve`, `clear`, `length`, `capacity`, `data`, and `output` indirectly. Helpers include `fillString` and `testAgainstLibc`, which compares selected formats against `snprintf`.

## Control Flow
Constructor, basic append, clear, and large-clear tests validate buffer state. Format tests cover `%d`, `%zd`, `%u`, `%zu`, `%x`, `%zx`, `%p`, `%s`, precision, left padding, integer min/max, zero padding, and boolean/numeric append overloads. `PotentialOverflows` fills near page-sized boundaries and appends wider fields. On Linux, `CapacityIncreaseFails` sets `RLIMIT_AS` to zero, verifies mmap failure is real, fills to current capacity, attempts growth, and checks the string remains bounded and terminated.

## Dependencies
The file includes `string_utils.h`, the unit test shim, `<limits.h>`, and on Linux `<sys/resource.h>`. The Linux failure test uses `MemMapT`, page-size helpers, `MAP_ALLOWNOMEM`, and process rlimit calls.

## Integration Points
`ScopedString` is used for allocator stats, timing reports, report formatting, and failure diagnostics. These tests protect formatting behavior expected by other test regexes and output consumers.

## Risks
The rlimit-based failure test may skip under qemu or environments where address-space limits do not prevent mmap. Formatting comparisons cover selected specifiers rather than full libc `printf` compatibility.

## Test/Build Signals
Passing tests confirm stable `ScopedString` construction, formatting, truncation safety, libc-aligned numeric output for covered formats, and graceful behavior when capacity growth fails.
