# Research: sources/llvm-project/clang-tools-extra/clangd/support/Threading.h

## Purpose

Declares clangd threading utilities, deadline-aware waits, async runners, and small concurrency helpers.

## Important APIs and Data Structures

Important APIs include `Semaphore`, `Deadline`, `wait()` helpers, `Notification`, `AsyncTaskRunner`, template async helpers, synchronized caches, and `PeriodicThrottler`.

## Control Flow

Callers construct primitives, pass `Deadline` values into waits, run named async work with captured `Context`, and use throttlers/caches for low-overhead coordination.

## Dependencies

Depends on clangd `Context`, LLVM function/twine utilities, standard atomics, condition variables, futures, mutexes, threads, and vectors.

## Integration Points

Used throughout clangd for background indexing, request handling, tests, and support services.

## Risks

Correctness depends on honoring lock ordering, deadline semantics, and the fact that some helpers spawn real threads rather than using a shared pool.

## Test and Build Signals

Signals are compile coverage and support tests for each synchronization primitive and async helper.
