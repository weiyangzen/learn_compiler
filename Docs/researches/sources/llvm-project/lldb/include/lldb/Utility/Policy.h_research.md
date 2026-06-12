# Research: sources/llvm-project/lldb/include/lldb/Utility/Policy.h

## Purpose
`Policy.h` models temporary execution/evaluation policy constraints in LLDB. It lets code distinguish public and private execution states and disable sensitive capabilities while running expressions or similar controlled operations.

## Important APIs/Data Structures
`Policy` contains `enum class View` with public/private state views and a nested `Capabilities` struct with booleans for expression evaluation, running all threads, trying all threads, breakpoint actions, frame providers, and frame recognizers. Static constructors include `PublicState`, `PrivateState`, and `PublicStateRunningExpression`. `PolicyStack` is a thread-local stack with `Get`, `Top`, `Push`, `Pop`, `Dump`, and RAII `Guard`.

## Control Flow
Code reads the active thread-local policy through `PolicyStack::Get().Top()`. Sensitive regions push a more restrictive policy, commonly through `PolicyStack::Guard`, and automatically pop it on scope exit. Dumping writes the active stack state to a `Stream`.

## Dependencies
The header depends on LLVM `SmallVector`, standard assert, and a forward declaration of `Stream`.

## Integration Points
Execution-control code, expression evaluation, breakpoint actions, frame provider loading, and recognizer execution can consult this stack to avoid unsafe reentrancy or user-visible side effects.

## Risks
Because the stack is thread-local, policy does not automatically propagate across worker threads. Manual push/pop mismatches can corrupt policy state, so the RAII guard is safer. Adding capabilities requires all policy constructors and consumers to agree on defaults.

## Test/Build Signals
Tests should cover default policy, nested guards, pop behavior, running-expression restrictions, and thread-local isolation. Build signals affect execution policy consumers rather than standalone compilation only.
