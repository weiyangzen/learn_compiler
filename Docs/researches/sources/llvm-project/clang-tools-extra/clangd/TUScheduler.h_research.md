# Research: sources/llvm-project/clang-tools-extra/clangd/TUScheduler.h

## Purpose
`TUScheduler.h` declares clangd's per-translation-unit scheduling layer. It coordinates file updates, async AST/preamble reads, diagnostics policy, retained AST memory, and parsing callbacks used by `ClangdServer`.

## Important APIs/data structures
`TUScheduler`, `TUScheduler::Options`, `WantDiagnostics`, `DebouncePolicy`, `ASTRetentionPolicy`, `PreambleThrottler`, `TUStatus`, `ASTAction`, `InputsAndAST`, `InputsAndPreamble`, and `ParsingCallbacks` are the central contracts. Important methods include `update()`, `remove()`, `run()`, `runQuick()`, `runWithAST()`, `runWithPreamble()`, `blockUntilIdle()`, `fileStats()`, and `profile()`.

## Control flow
Clients call `update()` with new `ParseInputs`; workers query the compilation database, debounce rebuilds, build preambles/ASTs, and invoke `ParsingCallbacks` for preamble ASTs, main ASTs, failed ASTs, status changes, and preamble publication. Read requests enter per-file worker queues through `runWithAST()` or `runWithPreamble()`, while generic work uses `run()` or `runQuick()` with scheduler semaphores.

## Dependencies
The header depends on clangd parse/compiler types, diagnostics, global compilation database, include-cleaner records, path/threading/context support, memory profiling, LLVM string containers, and `ParsedAST`/`PreambleData` forward declarations.

## Integration points
This is the contract between LSP/server features and the parsing pipeline. It feeds diagnostics, indexing, semantic features, file-status rendering, header include command tracking, and test synchronization.

## Risks
The class is explicitly not thread-safe for scheduling operations, so callers must serialize updates and removals. Cancellation and diagnostic eventual-consistency rules can skip obsolete results. Preamble throttling must pair `acquire()` with exactly one `release()`, and retained AST statistics are inherently racy.

## Test/build signals
Build validation comes from clangd targets including this header and linking the implementation. Runtime/test signals include correct file-status updates, deterministic `blockUntilIdle()` behavior, bounded AST retention, and parsing callbacks arriving in publish-safe order.
