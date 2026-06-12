# Research: sources/llvm-project/lldb/include/lldb/Core/FormatEntity.h

## Purpose
`FormatEntity.h` declares LLDB's format-string parser and formatter for debugger display templates. It turns strings containing debugger entities into an `Entry` tree and formats them against symbol, execution, address, and value-object context.

## Important APIs/Data Structures
`FormatEntity::Entry` has a large `Type` enum covering literal strings, escapes, variables, process/thread/target/module/file/frame/function/line-entry/progress fields, current-PC markers, and separators. It stores text, printf format, child alternatives, type, numeric data, `lldb::Format`, and dereference state. `Definition` describes legal parser nodes. `Formatter` owns context pointers and recursion tracking.

## Control Flow
`Parse` converts a format string into a root `Entry`. `Formatter::Format` recursively emits entries to a `Stream`, using `PushEntryType` to detect invalid recursion. `FormatStringRef` parses and formats in one call. `ExtractVariableInfo`, `AutoComplete`, `FormatFileSpec`, and `PrettyPrintFunctionArguments` provide targeted helpers.

## Dependencies
The header depends on LLDB enums/types, `Address`, `ExecutionContext`, `SymbolContext`, `ValueObject`, `FileSpec`, `CompletionRequest`, `Status`, `Stream`, `StringList`, and LLVM `ScopeExit`/`SmallVector`.

## Integration Points
Disassembly address formatting, stop descriptions, frame/function displays, prompt/progress formatting, and command completion all consume this API.

## Risks
The enum is a broad compatibility surface; adding/removing entries affects parser, formatter, autocomplete, and user settings. Recursive format expansion must be guarded to avoid infinite loops.

## Test/Build Signals
Tests should parse and format representative process/thread/frame/function/line/progress expressions, invalid recursion cases, variable extraction, and autocomplete candidates.
