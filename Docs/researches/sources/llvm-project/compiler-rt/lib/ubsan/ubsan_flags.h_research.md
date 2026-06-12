# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_flags.h

## Purpose

`ubsan_flags.h` declares the UBSan runtime flag storage and initialization interface.

## Important APIs and Data Structures

The central type is `Flags`, populated by expanding `ubsan_flags.inc`. It declares `ubsan_flags`, `flags()`, `InitializeFlags()`, `RegisterUbsanFlags()`, weak `__ubsan_default_options()`, and weak `__ubsan_default_suppressions()`.

## Control Flow

Runtime startup calls `InitializeFlags()`, which fills the global `ubsan_flags`. Handlers use the inline `flags()` accessor to read current policy without owning parser details.

## Dependencies

The header depends on sanitizer common flag parser declarations, sanitizer interface attributes, and the `UBSAN_FLAG` X-macro contract in `ubsan_flags.inc`.

## Integration Points

It is included by initialization, diagnostic, and handler files that need flag-controlled behavior, while leaving the actual parser implementation in `ubsan_flags.cpp`.

## Risks

The X-macro field list must remain valid C++ inside `struct Flags`. Weak default hooks are part of the ABI and must keep C linkage/signatures stable.

## Test and Build Signals

Build signals include successful expansion of all flags into fields and parser registrations. Runtime signals include handlers observing parsed flag values and downstream code linking weak default option symbols.
