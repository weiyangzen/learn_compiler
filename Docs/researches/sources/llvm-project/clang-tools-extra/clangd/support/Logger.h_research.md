# Research: sources/llvm-project/clang-tools-extra/clangd/support/Logger.h

## Purpose

Declares clangd's logging interface, formatted logging helpers, debug logging macro, stream logger, and formatted error helpers.

## Important APIs and Data Structures

Important APIs include `Logger::Level`, `Logger::indicator()`, `elog()`, `log()`, `vlog()`, `dlog`, `error()`, `LoggingSession`, and `StreamLogger`.

## Control Flow

Callers invoke formatted helper functions; implementation dispatches through the active `LoggingSession` or fallback stderr. `dlog` integrates with LLVM debug channels by source basename.

## Dependencies

Depends on LLVM debug, error, format, and raw stream support plus mutex.

## Integration Points

Integrated broadly across clangd support, indexing, LSP, tools, and tests.

## Risks

Format strings must match arguments, consumed `llvm::Error` values are moved, and logging level choices affect user-visible noise.

## Test and Build Signals

Signals are compile coverage, logger unit tests, and manual traces showing expected severity prefixes.
