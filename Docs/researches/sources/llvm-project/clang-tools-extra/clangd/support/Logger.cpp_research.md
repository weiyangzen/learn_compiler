# Research: sources/llvm-project/clang-tools-extra/clangd/support/Logger.cpp

## Purpose

Implements clangd's process-wide logging session, stream logger, and simple LLVM error construction.

## Important APIs and Data Structures

`LoggingSession`, global logger pointer, `detail::logImpl()`, `detail::debugType()`, `StreamLogger::log()`, `SimpleStringError`, and `detail::error()` are central.

## Control Flow

A logging session installs one global logger. Log calls format messages, dispatch to the installed logger or stderr fallback, and `StreamLogger` filters by level, timestamps, forwards to trace logging, serializes writes with a mutex, and flushes.

## Dependencies

Depends on `Logger.h`, tracing, LLVM chrono/error/format/raw stream APIs, and mutexes.

## Integration Points

Used by virtually all clangd components for diagnostics, verbose logs, debug-only logs, and formatted error creation.

## Risks

Only one logging session can be active; global state and fallback stderr logging make tests sensitive to session lifetime.

## Test and Build Signals

Signals are logging tests for level filtering, fallback behavior, error rendering, and thread-safe stream output.
