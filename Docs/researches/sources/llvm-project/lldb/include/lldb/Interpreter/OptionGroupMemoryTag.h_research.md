# Research: sources/llvm-project/lldb/include/lldb/Interpreter/OptionGroupMemoryTag.h

## Purpose
Declares a reusable option group for memory-tag display.

## Important APIs and Data Structures
`OptionGroupMemoryTag` stores a show-tags boolean, exposes option definitions, parse reset, `AnyOptionWasSet`, and `GetShowTags`.

## Control Flow
Memory-related commands include the group, parser records whether tag output was requested, and execution decides whether to read/display memory tags.

## Dependencies
Depends on option group/value boolean classes and execution context.

## Integration Points
Integrates with `Options`/`OptionGroupOptions` so command implementations can share common option definitions and parsed values without duplicating parser code.

## Risks
Memory tagging is architecture/platform-specific. Commands must validate target support before acting on the option.

## Test/Build Signals
Build signals come from compiling LLDB's Interpreter library and commands. Runtime coverage is usually through command interpreter tests, API tests that issue commands, completion/help tests, and scripted-interface tests where the declarations are implemented by a ScriptInterpreter backend.
