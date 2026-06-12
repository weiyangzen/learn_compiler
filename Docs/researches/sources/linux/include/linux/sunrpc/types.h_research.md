# Research: sources/linux/include/linux/sunrpc/types.h

## Purpose
Provides common SUNRPC includes and a small signal-pending shorthand shared by RPC headers.

## Important APIs/data structures
`signalled()` expands to `signal_pending(current)`.

## Control flow
Runtime use is a direct check of the current task's pending signal state.

## Dependencies
Depends on timers, scheduler signal state, workqueues, SUNRPC debug helpers, and lists.

## Integration points
Included by SUNRPC scheduler and related headers that need common kernel primitives and signal checks.

## Risks
The macro implicitly references `current`; it is only meaningful in process context where signal state matters.

## Test/build signals
Compile coverage and cancellation/signal handling in RPC tasks are the relevant signals.
