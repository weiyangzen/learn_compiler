# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/CompletionsRequestHandler.cpp

## Purpose
Implements DAP `completions` for debug-console command and expression input.

## Important APIs/data structures
Uses UTF-8/UTF-16 cursor conversion helpers, `CompletionsArguments`, `CompletionItem`, `SBCommandInterpreter`, `SBStringList`, DAP `ReplMode`, and frame selection.

## Control flow
Computes byte cursor position from DAP line/column, selects the frame context when present, detects command vs variable mode, handles command escape prefix stripping, calls LLDB completion for command and/or expression forms, and returns items with replacement length in UTF-16 code units.

## Dependencies
Depends on `DAP`, `LLDBUtils`, protocol types, LLDB command interpreter/string list, and LLVM UTF conversion utilities.

## Integration points
Uses `DAP::DetectReplMode`, `DAP::GetLLDBFrame`, client capabilities, and debugger command interpreter.

## Risks
Cursor conversion and partial-token length are sensitive to Unicode. Auto mode may return mixed command/expression suggestions.

## Test/build signals
Tests should cover multi-line input, Unicode columns, escape prefixes, hover/REPL contexts, frame-local variable completions, and empty/invalid cursor positions.
