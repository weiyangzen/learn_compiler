# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionArgParser.h

## Purpose
Declares conversion helpers for parsing primitive command option arguments.

## Important APIs and Data Structures
`OptionArgParser` provides static parsers such as `ToBoolean`, `ToChar`, integer/address-style conversions, and related success-pointer reporting.

## Control Flow
Option parsing code passes raw strings to these helpers, receives a parsed value or caller-specified failure value, and uses the success flag to diagnose invalid input.

## Dependencies
Depends on LLVM `StringRef`, LLDB scalar/format types, and standard conversion utilities in the implementation.

## Integration Points
Used by option groups and command option parsing throughout the interpreter.

## Risks
Ambiguous values, overflow, and failure defaults can hide user errors if success flags are ignored.

## Test/Build Signals
Build signals come from compiling LLDB's Interpreter library and commands. Runtime coverage is usually through command interpreter tests, API tests that issue commands, completion/help tests, and scripted-interface tests where the declarations are implemented by a ScriptInterpreter backend.
