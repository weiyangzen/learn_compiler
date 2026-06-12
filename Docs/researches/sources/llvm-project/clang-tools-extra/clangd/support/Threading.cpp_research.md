# Research: sources/llvm-project/clang-tools-extra/clangd/support/Threading.cpp

## Purpose

Implements synchronization primitives and async task helpers used by clangd.

## Important APIs and Data Structures

`Notification`, `Semaphore`, `AsyncTaskRunner`, `wait()` overloads, and `PeriodicThrottler` are the main implementations.

## Control Flow

`Notification` signals a condition variable once. `Semaphore` blocks until slots are available. `AsyncTaskRunner::runAsync()` captures current context, starts a named thread, tracks in-flight tasks, and notifies waiters on completion. `PeriodicThrottler` allows periodic actions based on atomic next-deadline state.

## Dependencies

Depends on `Threading.h`, tracing, LLVM scope exits/thread naming, condition variables, mutexes, futures, platform headers, and atomics.

## Integration Points

Integrated with clangd background work, request scheduling, and tests requiring deterministic waits.

## Risks

Risks include detached thread lifetime, missed context propagation if callers bypass helpers, platform-specific thread naming/priority code, and deadlocks if waits hold unrelated locks.

## Test and Build Signals

Signals are threading unit tests for notification, semaphore capacity, async wait deadlines, context propagation, and throttling cadence.
