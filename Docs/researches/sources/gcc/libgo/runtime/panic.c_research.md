# Research: sources/gcc/libgo/runtime/panic.c

## Purpose
This file contains low-level C-side panic helpers used by libgo runtime code that cannot directly construct or route Go panics. It turns C strings into Go panic/error objects and enforces invariants around when a panic is allowed.

## Important APIs/data structures
- `runtime_throw(const char *)`: converts a C string to a Go string and invokes `runtime.throw`.
- `runtime_panicstring(const char *)`: validates runtime state, wraps the C string as an error object, and calls `runtime.gopanic`.
- `runtime_abort()`: plain process abort exported as `runtime.abort`.
- Uses `G`, `M`, and `Eface` from `runtime.h`.

## Control flow
`runtime_throw` is the hard-fail path: it calls `runtime_gostringnocopy` and dispatches to the Go `gothrow` routine, which does not return. `runtime_panicstring` is softer but guarded: it retrieves the current `G`, checks for impossible or unsafe states (`gp == nil`, `gp->m == nil`, not running on current goroutine stack, malloc in progress, preemption disabled, locks held), prints diagnostics for failures, and escalates to `runtime_throw` when invariants are broken. In the normal case it builds an `error` object via `runtime_newErrorCString` and passes it to `runtime_panic`.

## Dependencies
- `runtime.h` for goroutine/thread state and printing.
- Go-side symbols `runtime.throw`, `runtime.gopanic`, `runtime.NewErrorCString`.
- libc `abort`.

## Integration points
- Used by C runtime code to report unrecoverable failures or convert C-level panic strings into ordinary Go panics.
- Closely tied to scheduler and malloc state through `gp->m`.

## Risks
- The checks intentionally crash on panic-in-runtime-critical-state; that protects invariants but makes failures abrupt.
- `runtime_newErrorCString` depends on the original C string pointer remaining valid long enough for error construction.

## Test/build signals
- Small file with no local tests; exercised indirectly by runtime fatal paths and panic-producing runtime helpers.
- The explicit state checks are diagnostic signals that the runtime expects panics only from well-defined goroutine contexts.
