# Research: sources/gcc/libsanitizer/asan/asan_flags.inc

## Purpose
This macro list is the canonical definition of ASan-specific runtime flags, their defaults, and their user-facing descriptions. It centralizes flag schema so multiple consumers can generate storage, defaults, and parser registrations from a single source.

## Important APIs/Data Structures
Each `ASAN_FLAG(Type, Name, DefaultValue, Description)` entry defines one field in `Flags` and one parser registration site in `asan_flags.cpp`. The list covers heap quarantine sizes, redzones, string replacement, stack-use-after-return, fill-byte behavior, poisoning toggles, ODR detection, init-order checks, activation behavior, pointer-pair checking, container overflow detection, and several platform-specific switches.

## Control Flow
There is no direct runtime flow in the include file. It participates in runtime setup by being re-included under different macro definitions to produce `Flags` members, default initializers, and command-line/environment parser bindings.

## Dependencies
The file depends on the includer defining `ASAN_FLAG` and on surrounding code providing types like `SANITIZER_LINUX`, `SANITIZER_ANDROID`, and other platform macros used in default-value expressions.

## Integration Points
`asan_flags.h` uses it to define the `Flags` layout, while `asan_flags.cpp` uses it for defaults and parser registration. `asan_activation_flags.inc` is effectively a filtered companion list for the subset of these options that may be changed during reactivation.

## Risks
Because this list is the single source of truth, mistakes here propagate everywhere. Changing defaults can alter runtime behavior globally, and removing or renaming fields breaks parser bindings, activation support, and any code that reads `flags()->Name`.

## Test/Build Signals
The presence of descriptions for each flag is a signal that they are intended to surface through `help` output. Runtime validation comes from parser coverage and from tests that rely on these toggles changing allocator, stack, global, or reporting behavior as documented.
