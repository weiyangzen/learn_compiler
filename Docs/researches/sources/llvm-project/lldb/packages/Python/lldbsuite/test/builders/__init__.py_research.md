# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/builders/__init__.py

## Purpose
`builders/__init__.py` provides the factory for selecting a make-based test binary builder appropriate for the target platform.

## Important APIs/Data Structures
`get_builder(platform)` returns `BuilderDarwin` for Apple-family platform names (`bridgeos`, `darwin`, `ios`, `macosx`, `tvos`, `watchos`, `xros`) and otherwise returns the generic `Builder`.

## Control Flow
The function checks the platform string against a list, imports the platform-specific class lazily when needed, and constructs a new builder instance.

## Dependencies
It depends lazily on `.darwin.BuilderDarwin` or `.builder.Builder`.

## Integration Points
Test cases that need to build inferiors can ask this package for a builder rather than instantiating a platform-specific class directly.

## Risks
Platform matching is string-based. New Apple platform spellings must be added here or they will silently use the generic builder and miss Darwin-specific signing, SDK, and dSYM behavior.

## Test/Build Signals
Signals include correct make argument generation on Darwin targets and generic build behavior elsewhere. Incorrect selection shows up as missing entitlements, bad SDK handling, or build failures in platform-specific tests.
