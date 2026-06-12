# Research: sources/llvm-project/libcxx/include/__utility/private_constructor_tag.h

## Purpose
Defines an internal tag type for restricting constructor access without exposing semantic state.

## Important APIs/Data Structures
`struct __private_constructor_tag {}` is an empty marker.

## Control Flow
No runtime flow; functions or constructors accept the tag to distinguish internal-only call paths.

## Dependencies
Only includes `__config`.

## Integration Points
Used by library types that need a public syntactic constructor but want construction gated through internal factories.

## Risks
If exposed through public APIs, users could name the tag unless access is otherwise constrained. It should remain internal and empty.

## Test/Build Signals
Build signals are indirect from classes using the tag; static tests can ensure it stays empty/trivial.
