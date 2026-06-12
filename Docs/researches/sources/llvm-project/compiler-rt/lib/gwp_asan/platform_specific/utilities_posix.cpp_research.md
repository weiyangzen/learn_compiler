# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/utilities_posix.cpp

## Purpose
This file implements fatal utility functions for POSIX GWP-ASan builds, with Android/Bionic-specific abort-message support.

## Important APIs/Data Structures
It implements `gwp_asan::die()` and `gwp_asan::dieWithErrorCode()`. On Bionic it uses weak `android_set_abort_message` when present; otherwise it aborts. On non-Bionic it writes to stderr and traps.

## Control Flow
Fatal functions either set an abort message and call `abort()`, or print formatted error text and call `__builtin_trap()`. Error-code formatting uses stack allocation.

## Dependencies
It depends on platform C headers, `definitions.h` on Bionic, and standard formatting/string functions.

## Integration Points
All POSIX allocator mapping and validation checks eventually use these utilities for unrecoverable platform failures.

## Risks
These functions are terminal and should remain allocation-free or low-risk. Android weak-symbol handling must tolerate missing abort-message support.

## Test/Build Signals
Build success across Bionic and non-Bionic POSIX targets is the main signal. Unit tests generally avoid intentionally triggering these fatal platform failures.
