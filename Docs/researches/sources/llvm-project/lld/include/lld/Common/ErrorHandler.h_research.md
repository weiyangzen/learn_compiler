# Research: sources/llvm-project/lld/include/lld/Common/ErrorHandler.h

## Purpose
Declares LLD's shared diagnostic, fatal-error, warning, logging, synchronized stream, and error-stripping utilities.

## Important APIs/Data Structures
`ErrorHandler` tracks counts, limits, fatal-warning mode, verbosity, diagnostic style, output buffers, streams, and cleanup callback. Free functions include `error`, `fatal`, `warn`, `message`, `log`, `errorCount`, `exitLld`, `diagnosticHandler`, `checkError`, `check`, `check2`, and macro `CHECK`. `SyncStream` batches thread-safe output.

## Control Flow
Code reports recoverable errors and continues to checkpoints, uses `fatal` for unrecoverable corrupt-input paths, and uses `check` helpers to unwrap LLVM error values. The handler serializes stream writes and enforces error limits.

## Dependencies
Depends on common LLVM imports, LLVM errors, file output buffers, raw streams, STL extras, small strings, mutexes, and diagnostics.

## Integration Points
All LLD frontends and backends depend on this API for diagnostics and output-buffer ownership.

## Risks
Continuing after `error` requires callers to substitute sane dummy values. Overusing `fatal` hurts library use. Threaded diagnostics must use the synchronized paths.

## Test/Build Signals
Diagnostic format tests, error-limit tests, warning-as-error tests, and multi-threaded linker paths provide signals; compilation catches API drift.
