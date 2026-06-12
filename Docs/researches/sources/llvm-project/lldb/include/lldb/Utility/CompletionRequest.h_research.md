# Research: sources/llvm-project/lldb/include/lldb/Utility/CompletionRequest.h

## Purpose

`CompletionRequest.h` declares data structures for command-line completion requests and de-duplicated completion results.

## Important APIs and Data Structures

- `CompletionMode` distinguishes normal token completion, partial token completion, and whole-line rewrite.
- `CompletionResult::Completion` stores completion text, description, and mode.
- `CompletionResult` stores completions plus a unique-key set to filter duplicates.
- `CompletionRequest` stores raw command text, cursor position, parsed `Args`, cursor argument index/character position, max result count, and a private result sink.
- APIs include `AddCompletion()`, `TryCompleteCurrentArg()`, `AddCompletions()`, `ShiftArguments()`, `AppendEmptyArgument()`, and cursor/raw-line accessors.

## Control Flow

A request is built from raw input and cursor position. Completion providers inspect the parsed line and current argument prefix, then add matching completions until the configured max is reached. Results are collected through `CompletionResult` and can later be exported as match and description lists.

## Dependencies

The header depends on `Args`, `StringList`, `LLDBAssert`, LLVM `StringRef`/`StringSet`, numeric limits, and standard vectors/strings.

## Integration Points

Command interpreters, option completers, file/path completers, and architecture completion (`ArchSpec::AutoComplete`) use this interface.

## Risks

Cursor index and argument character position must stay synchronized when shifting or appending arguments. Whole-line rewrites are intentionally disallowed in `TryCompleteCurrentArg()`. Providers cannot inspect existing results, preserving isolation but requiring independent duplicate handling through keys.

## Test/Build Signals

Signals include duplicate filtering, max result limiting, normal/partial/rewrite mode preservation, correct prefix filtering, and cursor behavior at empty trailing arguments.
