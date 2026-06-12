# Research: sources/llvm-project/lld/Common/ErrorHandler.cpp

## Purpose
This file implements lld's common diagnostic and termination machinery. It centralizes stdout/stderr selection, verbose logging, warnings, errors, fatal exits, LLVM diagnostic bridging, error limits, Visual Studio diagnostic locations, optional external error-handling scripts, output-buffer discard on exit, and synchronized stream-style diagnostic emission.

## Important APIs/Data Structures
Global wrappers include `errorHandler`, `error`, tagged `error`, `fatal`, `log`, `message`, `warn`, `errorCount`, `outs`, `exitLld`, `diagnosticHandler`, and `checkError`. `ErrorHandler` stores output streams, flags such as `exitEarly`, `disableOutput`, `fatalWarnings`, `suppressWarnings`, `vsDiagnostics`, `errorLimit`, `errorHandlingScript`, diagnostic prefix state, mutex, and an optional output buffer. `SyncStream::~SyncStream` dispatches buffered diagnostics by level.

## Control Flow
Drivers initialize the handler with output streams and mode flags. Diagnostics acquire a mutex before printing, choose colors if available, and update separator state for multiline messages. Warnings can become errors or be suppressed. Errors respect `errorLimit` and may call `exitLld` when early exit is enabled. `fatal` emits an error and exits. `exitLld` discards uncommitted output, rethrows crash-recovery signals, runs LLVM shutdown when safe, flushes streams, and calls process exit without cleanup.

## Dependencies
The file depends on common context, LLVM Twine, IR diagnostic classes, crash recovery, managed statics, process/program helpers, raw streams, and C++ regex. It uses the active `CommonLinkerContext` for global handler access.

## Integration Points
All lld components report diagnostics through these wrappers. LLVM LTO/codegen diagnostics can be bridged through `diagnosticHandler`. COFF and other drivers use Visual Studio mode for IDE-clickable locations. Output writers rely on `exitLld` to discard uncommitted buffers on failure.

## Risks
Regex-based Visual Studio location extraction must track diagnostic text formats. External error-handling scripts can introduce confusing secondary errors. `exitLld` intentionally avoids normal cleanup and must flush before process exit. The global context dependency means diagnostics before context setup or after destruction can assert.

## Test/Build Signals
Tests should cover warning suppression/fatal warnings, error limits, multiline formatting, colored and disabled output, VS diagnostics for undefined and duplicate symbols, tagged error scripts, LLVM diagnostic severity mapping, fatal output discard, and repeated library-mode cleanup.
