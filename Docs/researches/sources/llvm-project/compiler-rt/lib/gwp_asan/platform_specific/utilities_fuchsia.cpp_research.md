# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/utilities_fuchsia.cpp

## Purpose
This file implements fatal utility functions for Fuchsia GWP-ASan builds.

## Important APIs/Data Structures
It implements `gwp_asan::die()` and `gwp_asan::dieWithErrorCode()`, logging through `__sanitizer_log_write` and terminating with `__builtin_trap()`.

## Control Flow
`die()` writes the message and traps. `dieWithErrorCode()` converts a Zircon status to a string, formats a stack buffer with `alloca`/`snprintf`, logs it, and traps.

## Dependencies
It depends on `utilities.h`, alloca, stdio/string functions, and Zircon sanitizer/status APIs.

## Integration Points
Allocator platform code calls `check`/`checkWithErrorCode` helpers, which use these fatal functions on failures.

## Risks
Fatal paths must avoid heap allocation. Stack buffer sizing must account for message and status string lengths.

## Test/Build Signals
Fuchsia build success validates API availability. Death tests may indirectly exercise fatal failure behavior if platform calls fail.
