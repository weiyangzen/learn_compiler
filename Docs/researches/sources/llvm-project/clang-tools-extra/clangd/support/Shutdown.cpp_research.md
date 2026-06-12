# Research: sources/llvm-project/clang-tools-extra/clangd/support/Shutdown.cpp

## Purpose

Implements clangd shutdown state and emergency abort behavior.

## Important APIs and Data Structures

`abortAfterTimeout()`, static atomic `ShutdownRequested`, `requestShutdown()`, and `shutdownRequested()` are central.

## Control Flow

`abortAfterTimeout()` detaches a thread that aborts after a timeout. `requestShutdown()` marks shutdown and aborts if called repeatedly. `shutdownRequested()` lets long-running code observe shutdown state.

## Dependencies

Depends on `Shutdown.h`, atomics, chrono, threads, and C abort.

## Integration Points

Integrated with server shutdown flows and loops that should stop accepting expensive work once shutdown begins.

## Risks

Repeated shutdown intentionally aborts, so misuse can turn graceful shutdown into process termination. Detached timeout thread is intentionally blunt.

## Test and Build Signals

Signals are shutdown tests for state transitions plus manual/server tests that exit cleanly after LSP shutdown.
