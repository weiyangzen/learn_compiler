# Research: sources/llvm-project/libc/src/__support/threads/fork_callbacks.h

## Purpose
Declares the internal fork callback registration and invocation interface.

## Important APIs/Data Structures
Defines `ForkCallback = void(void)` and declares `register_atfork_callbacks`, `invoke_prepare_callbacks`, `invoke_parent_callbacks`, and `invoke_child_callbacks`.

## Control Flow
The header contains declarations only; implementation dispatches to the callback manager in the corresponding `.cpp` file.

## Dependencies
Depends only on libc config macros.

## Integration Points
Used by public atfork APIs and fork implementation code to coordinate registered callbacks.

## Risks
The declaration name `prepare_cd` appears to be a typo but does not affect ABI. Semantics depend on the implementation's ordering and locking.

## Test/Build Signals
Compilation confirms signature agreement. Runtime tests should register callbacks and ensure all three fork phases call the expected functions.
