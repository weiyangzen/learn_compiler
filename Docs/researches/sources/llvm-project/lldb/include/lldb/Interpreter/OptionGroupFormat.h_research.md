# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionGroupFormat.h

## Purpose
Declares the common formatting options used by memory/register/value commands.

## Important APIs and Data Structures
`OptionGroupFormat` stores `OptionValueFormat`, byte size, count, and element count values, exposes definitions and parse reset, and provides getters for each value.

## Control Flow
Command parsing fills format and sizing fields; execution reads them to choose display format and data grouping.

## Dependencies
Depends on option group/value classes, LLDB `Format` enum, and execution context.

## Integration Points
Integrates with `Options`/`OptionGroupOptions` so command implementations can share common option definitions and parsed values without duplicating parser code.

## Risks
Formatting commands are sensitive to defaults and unit interpretation. Invalid byte size or count combinations can lead to bad memory reads or misleading output.

## Test/Build Signals
Build signals come from compiling LLDB's Interpreter library and commands. Runtime coverage is usually through command interpreter tests, API tests that issue commands, completion/help tests, and scripted-interface tests where the declarations are implemented by a ScriptInterpreter backend.
