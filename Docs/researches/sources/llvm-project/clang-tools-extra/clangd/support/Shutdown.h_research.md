# Research: sources/llvm-project/clang-tools-extra/clangd/support/Shutdown.h

## Purpose

Declares utilities for detecting and enforcing clangd process shutdown.

## Important APIs and Data Structures

Exports `abortAfterTimeout()`, `requestShutdown()`, and `shutdownRequested()`, plus small helpers/macros in the header for shutdown-aware control flow.

## Control Flow

Callers request shutdown, poll the global state, and optionally arm an abort deadline to avoid hanging forever.

## Dependencies

Depends on chrono, errno/type-trait/utility headers, and the implementation in `Shutdown.cpp`.

## Integration Points

Used by server lifecycle code and support utilities that need to stop after shutdown.

## Risks

Global process state means tests must isolate or reset behavior by process; APIs are not scoped per server instance.

## Test and Build Signals

Signals are build coverage and lifecycle tests around LSP shutdown and forced-abort paths.
