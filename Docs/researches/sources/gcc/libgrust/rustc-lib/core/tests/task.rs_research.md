# Research: sources/gcc/libgrust/rustc-lib/core/tests/task.rs

## Purpose
Checks that `core::task::Poll` exposes `is_ready` and `is_pending` in const contexts.

## Important APIs/data structures
- `core::task::Poll<usize>`
- `Poll::Pending`
- `Poll::is_ready()`
- `Poll::is_pending()`

## Control flow
The single test defines a constant `Poll::Pending`, derives two constant booleans from it, and asserts the expected values at runtime.

## Dependencies
- Depends only on `core::task::Poll`.

## Integration points
- Acts as API-surface coverage for const-friendly task/poll state inspection used by async infrastructure.

## Risks
- Narrow scope: does not test `Poll::Ready` or broader async interactions.
- Purely about const usability and basic state semantics.

## Test/build signals
- Compile-time acceptance of const method calls is the primary signal.
- Runtime assertions verify those const-evaluated results are correct.
