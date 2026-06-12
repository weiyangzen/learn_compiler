# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionGroupBoolean.h

## Purpose
Declares a reusable single-boolean option group.

## Important APIs and Data Structures
`OptionGroupBoolean` wraps one `OptionDefinition` and an `OptionValueBoolean`, exposes definitions, parse-start reset, and mutable/const value access.

## Control Flow
The option group is configured with metadata, parsing updates the boolean value, and command execution reads `GetOptionValue`.

## Dependencies
Depends on `OptionGroup`, `OptionDefinition`, `OptionValueBoolean`, and execution context.

## Integration Points
Integrates with `Options`/`OptionGroupOptions` so command implementations can share common option definitions and parsed values without duplicating parser code.

## Risks
The default value and `OptionWasSet` state can be more important than the final bool; commands must not conflate unspecified with false.

## Test/Build Signals
Build signals come from compiling LLDB's Interpreter library and commands. Runtime coverage is usually through command interpreter tests, API tests that issue commands, completion/help tests, and scripted-interface tests where the declarations are implemented by a ScriptInterpreter backend.
