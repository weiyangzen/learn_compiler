# Research: sources/llvm-project/lldb/source/Utility/CompletionRequest.cpp

## Purpose
`CompletionRequest.cpp` implements the data containers used by LLDB tab-completion providers. It stores the command line, cursor position, parsed completion context, and the final set of candidate completions with optional descriptions and modes.

## Important APIs/data structures
The key types are `CompletionRequest`, `CompletionResult`, and `CompletionResult::Completion`. Important APIs include the `CompletionRequest` constructor, `CompletionResult::AddResult`, `CompletionResult::GetMatches`, `CompletionResult::GetDescriptions`, and `Completion::GetUniqueKey`.

## Control flow
The request constructor captures command text and cursor-derived fields for later completers. Results are inserted through `AddResult`, which builds a `Completion` object and stores it in the result set. `GetUniqueKey` combines completion text and mode-relevant data so duplicates can be suppressed. `GetMatches` and `GetDescriptions` serialize stored completions into `StringList` outputs for clients.

## Dependencies
The file depends on `CompletionRequest.h`; the header provides most type declarations and pulls in LLDB completion enums and `StringList`.

## Integration points
Command interpreter completion, architecture completion, option completion, expression completion, and client-facing completion APIs all consume this request/result representation.

## Risks
Duplicate handling depends on the unique key matching the UI-visible semantics. If descriptions and completion strings diverge, clients can display mismatched completion help. Cursor and parsed-position fields are sensitive to off-by-one errors in callers.

## Test/build signals
`CompletionRequest.cpp` builds into `lldbUtility`. Tests should cover duplicate filtering, description extraction, completion modes, empty completions, and command-line/cursor boundary positions.
