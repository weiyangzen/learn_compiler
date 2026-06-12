# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidNonConstGlobalVariablesCheck.h

## Purpose
Declares the check for non-const global variables and global access to mutable objects.

## Important APIs/data structures
Stores `AllowInternalLinkage` and `AllowThreadLocal`, and overrides matcher registration, diagnostics, and option storage.

## Control flow
Construction initializes both filters, while the implementation uses them to decide which global declarations to match.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by implementation and module registration.

## Risks
Both option fields should be serialized consistently; the current implementation stores only `AllowInternalLinkage`.

## Test/build signals
Tests should include option round-tripping and matching behavior for both filters.

## Additional scope note
The two options identify the expected false-positive controls: internal-linkage globals and thread-local globals are policy choices rather than matcher limitations.
