# Research: sources/linux/drivers/android/binder/error.rs

## Purpose

This file defines the Rust Binder error model used when a failure should be returned through the Binder protocol rather than only through syscall errno. It separates transport-level Binder replies like `BR_DEAD_REPLY` from the underlying kernel `Error` that may also need to be surfaced as extended-error context.

## Important APIs/Data Structures

- `type BinderResult<T = ()>` is the crate-local result alias using `BinderError`.
- `BinderError` contains `reply: u32` and `source: Option<Error>`.
- Constructors `new_dead`, `new_frozen`, and `new_frozen_oneway` encode distinct Binder reply classes.
- `is_dead()` provides a small semantic helper for dead-target detection.
- `From<Error>`, `From<kernel::fs::file::BadFdError>`, and `From<kernel::alloc::AllocError>` convert common kernel failures into Binder-level failures.
- A custom `Debug` implementation prints symbolic names for common Binder reply variants.

## Control Flow

- Callers create explicit Binder reply errors for dead or frozen peers when protocol semantics demand a specific `BR_*` response.
- Generic kernel failures convert through `From<Error>` into `BR_FAILED_REPLY` while preserving the source errno for later extended-error reporting.
- Allocation failures are normalized to `BR_FAILED_REPLY` with `ENOMEM`, ensuring callers do not need separate manual mapping logic.
- Debug output chooses symbolic names for the common Binder reply codes and falls back to a generic struct print for anything else.

## Dependencies

- Binder protocol constants from `crate::defs`.
- Kernel Rust `Error` handling and formatting support.
- File and allocation error types for the conversion implementations.

## Integration Points

- Transaction and object-translation code can return `BinderResult` when a failure should propagate over Binder transport semantics.
- Extended-error reporting can inspect `source` to recover the errno that caused a `BR_FAILED_REPLY`.
- Code that distinguishes dead peers from generic failures can use `is_dead()` instead of pattern-matching raw reply integers.

## Risks

- `BinderError` represents two channels at once: Binder reply code and optional source errno. Callers that look at only one field may miss important diagnostics.
- Not every reply variant preserves a source errno, so tooling that expects one for all failures will be incomplete.
- Future Binder reply codes need deliberate constructor or debug-format support or they will degrade into generic numeric handling.

## Test/Build Signals

- Build signal: the file is small and conversion-heavy, so drift in kernel error types or Binder constants should compile-break immediately.
- Behavioral signal: dead/frozen paths should map to `BR_DEAD_REPLY`, `BR_FROZEN_REPLY`, or `BR_TRANSACTION_PENDING_FROZEN` rather than generic `BR_FAILED_REPLY`.
- Diagnostic signal: when `BR_FAILED_REPLY` occurs, the optional `source` should preserve the errno used for extended-error propagation.
