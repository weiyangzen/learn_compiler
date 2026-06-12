# Research: sources/llvm-project/compiler-rt/lib/msan/msan_poisoning.h

## Purpose
Declares MSan internal helpers for shadow and origin propagation.

## Important APIs/Data Structures
Declares origin query/copy functions, `MoveShadowAndOrigin`, `CopyShadowAndOrigin`, `CopyMemory`, `SetShadow`, `SetOrigin`, and `PoisonMemory`. The API consistently treats `dst`, `src`, and `ptr` arguments as application addresses.

## Control Flow
No implementation flow is present. Comments define key semantics: copy origins only for poisoned memory, handle memmove semantics for shadow/origin, and mark memory uninitialized with origins.

## Dependencies
Includes `msan.h` for mapping macros, types, and `StackTrace`.

## Integration Points
Used by allocator, interceptors, dl helpers, and core interface functions to share a single shadow/origin implementation.

## Risks
Callers must pass application addresses and valid stack traces where origin chaining is required. Misusing `CopyShadowAndOrigin` versus `MoveShadowAndOrigin` can corrupt overlapping origin ranges.

## Test/Build Signals
Compile coverage comes from all poisoning users. Runtime tests for memory intrinsics and origin tracking validate the declared contract.
