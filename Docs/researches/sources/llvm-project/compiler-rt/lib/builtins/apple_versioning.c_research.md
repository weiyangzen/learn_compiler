# Research: sources/llvm-project/compiler-rt/lib/builtins/apple_versioning.c

## Purpose
Provides Apple-specific symbol availability fences so compiler-rt does not provide builtin symbols that are expected to come from the platform runtime on particular OS/version combinations.

## Important APIs/Data Structures
The important constructs are availability macros such as `NOT_HERE_BEFORE_10_6`, `NOT_HERE_IN_10_8_AND_EARLIER`, and ARM dynamic-runtime guards. They apply `__attribute__((visibility("hidden")))`/unavailable declarations to many builtin symbols according to deployment target macros from `<Availability.h>`.

## Control Flow
On Apple builds, preprocessor branches select macOS/iOS and architecture-specific symbol lists. The file emits declarations or references that make unavailable symbols fail or disappear as intended. On non-Apple builds it falls back to a harmless `avoid_empty_file` declaration.

## Dependencies
Depends on `__APPLE__`, deployment-target macros in `<Availability.h>`, architecture macros such as `__powerpc__` and `__arm__`, and dynamic/static build macros.

## Integration Points
Integrated into compiler-rt's Apple builtins build to coordinate with libSystem/libgcc_s availability. It protects ABI compatibility when the same builtin name may already be supplied by the OS runtime.

## Risks
The risk is deployment-target drift: an incorrect version fence can create duplicate symbols, missing symbols, or weak runtime behavior that only appears on older OS versions. Macro-only logic is also easy to break when adding new Apple platforms.

## Test/Build Signals
Build signals are Apple target builds across deployment versions and architectures. Link tests are especially important: they should verify both absence and presence of symbols for the intended minimum OS settings.
