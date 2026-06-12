# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_flags.h

## Purpose
Declares the TSan `Flags` structure and flag initialization entry point.

## Important APIs/Data Structures
Important declarations are optional Apple `LockDuringWriteSetting`, `struct Flags : DDFlags`, `Flags::SetDefaults`, `Flags::ParseFromString`, and `InitializeFlags`.

## Control Flow
The header expands `tsan_flags.inc` into fields; implementation supplies defaults and parsing.

## Dependencies
Depends on sanitizer common flags and deadlock detector flags.

## Integration Points
Included by TSan runtime files that need configuration values and by some user-facing contexts noted in the header.

## Risks
Because it may be included into user code, dependencies and declarations must remain conservative. Field order/layout follows the `.inc` file expansion.

## Test/Build Signals
Build signal is successful inclusion in runtime and any user-code contexts; runtime signal is provided by `tsan_flags.cpp`.
