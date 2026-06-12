# Research: sources/llvm-project/compiler-rt/lib/asan/asan_flags.inc

## Purpose
This macro include file is the authoritative ASan-specific runtime flag list. It is used to generate `Flags` fields, defaults, and parser registrations.

## Important APIs/Data Structures
Every entry uses `ASAN_FLAG(Type, Name, DefaultValue, Description)`. Covered areas include quarantine sizing, redzones, global reporting, init-order checking, string and intrinsic replacement, fake stack settings, fill bytes, poisoning controls, allocator mismatch checks, ODR detection, suppressions, halt behavior, realloc-zero behavior, link-order verification, and Windows RTL heap hooks.

## Control Flow
There is no standalone control flow. Consumers define `ASAN_FLAG` differently to initialize defaults, declare struct members, or register parser entries.

## Dependencies
Default expressions depend on platform macros such as `SANITIZER_LINUX`, `SANITIZER_ANDROID`, `SANITIZER_APPLE`, `SANITIZER_WINDOWS`, and `ASAN_LOW_MEMORY`.

## Integration Points
`asan_flags.h` and `asan_flags.cpp` include this file. Runtime subsystems read the resulting fields to control allocator behavior, fake stack creation, global metadata handling, interceptors, and diagnostics.

## Risks
Invalid defaults can fail `ProcessFlags()` checks. Platform-dependent defaults must remain consistent with supported runtime code. Descriptions are user-facing help text, so stale wording misleads debugging.

## Test/Build Signals
Builds catch missing `ASAN_FLAG` definitions and type errors. Option parser tests should check defaults, environment overrides, and platform-specific default expectations.
