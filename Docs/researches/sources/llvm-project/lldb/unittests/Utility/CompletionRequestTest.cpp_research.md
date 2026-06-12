# Research: sources/llvm-project/lldb/unittests/Utility/CompletionRequestTest.cpp

## Purpose
Tests command-line completion request parsing, cursor accounting, result addition, duplicate filtering, and ownership of completion strings.

## Important APIs/Data Structures
Uses `CompletionRequest`, `CompletionResult`, `StringList`, `CompletionMode`, `Args`, and methods such as `GetRawLine`, `GetRawLineWithUnusedSuffix`, `GetRawCursorPos`, `GetCursorIndex`, `GetParsedLine`, `GetCursorArgumentPrefix`, `TryCompleteCurrentArg`, `ShiftArguments`, and `AddCompletion`.

## Control Flow
The constructor test truncates the raw line at the cursor while preserving unused suffix. Fake-last-arg checks insertion of an empty parsed arg after trailing space. Completion tests add matching and nonmatching candidates, verify partial mode, shift away leading arguments, filter exact duplicates, preserve distinct descriptions, and ensure string inputs are copied.

## Dependencies
Depends on `lldb/Utility/CompletionRequest.h` and GTest.

## Integration Points
Feeds LLDB command interpreter tab completion, option completion, and result rendering.

## Risks
Cursor positions must stay consistent between raw and parsed forms. Duplicate filtering is keyed by both text and description, so behavior changes can alter user-visible completion lists.

## Test/Build Signals
Part of `UtilityTests`; failures point to command completion parsing or result aggregation regressions.
