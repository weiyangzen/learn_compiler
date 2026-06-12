# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/invoke.h

## Purpose
Implements callable invocation including member pointers.

## Important APIs/Data Structures
`invoke_dispatcher` specializations and `cpp::invoke`.

## Control Flow
Dispatch chooses ordinary callable invocation or member pointer access/call, forwarding object and arguments.

## Dependencies
Depends on decay and forward utilities.

## Integration Points
Used by `invoke_result`, functional constraints, and generic callback code.

## Risks
Member pointer dispatch with references/pointers is subtle and must preserve value categories.

## Test/Build Signals
Compile tests for free functions, functors, member functions, and data members.
