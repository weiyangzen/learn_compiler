# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/VirtualNearMissCheck.h

## Purpose
Declares the C++ check for near-miss virtual overrides.

## Important APIs/data structures
Provides memoized helpers `isPossibleToBeOverridden` and `isOverriddenByDerivedClass`, DenseMap caches, and fixed `EditDistanceThreshold = 1`.

## Control flow
The implementation uses the caches to avoid recomputing base-method eligibility and derived override status during per-method checks.

## Dependencies
Depends on `ClangTidyCheck.h` and `llvm/ADT/DenseMap.h`.

## Integration points
Included by the implementation; no registration file for bugprone is listed.

## Risks
The fixed threshold and cache keys are part of behavior; cache invalidation is not needed per check object but would matter if reused across AST contexts.

## Test/build signals
Build validates DenseMap key support for method/record pointer pairs; tests should verify cache-neutral behavior across multiple classes.

## Additional scope note
The memoization maps are part of the class state because each translation unit can contain many derived methods; caching avoids repeating base-method possibility and override checks during matcher callbacks.
