# Research: sources/llvm-project/lldb/source/Commands/CommandObjectScripting.h

## Purpose
This header declares `CommandObjectMultiwordScripting`, the top-level command object for LLDB scripting commands.

## Important APIs/data structures
- `CommandObjectMultiwordScripting` derives from `CommandObjectMultiword`.
- It provides a constructor that takes `CommandInterpreter &` and an overridden destructor.

## Control flow
The header has no runtime control flow. The implementation constructor registers the `scripting run` and `scripting extension` command groups.

## Dependencies
It includes only `lldb/Interpreter/CommandObjectMultiword.h`, leaving script interpreter, plugin manager, and option parsing dependencies in the implementation.

## Integration points
This class is the command interpreter entry point for executing scripting-language snippets and listing scripting extension templates.

## Risks
The class is small, but changing the type or constructor would break registration. Exposing script interpreter details here would increase compile dependencies unnecessarily.

## Test/build signals
Build coverage comes from compiling `CommandObjectScripting.cpp`. Runtime command-tree checks should verify `help scripting`, `scripting run`, and `scripting extension list`.
