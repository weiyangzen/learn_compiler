# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/CPlusPlus/CommandObjectCPlusPlus.h

## Purpose
Declares the LLDB command objects for C++ language runtime commands.

## Important APIs and Data Structures
`CommandObjectCPlusPlusDemangle` is a parsed command with a constructor and `DoExecute`. `CommandObjectCPlusPlus` is a multiword command whose constructor installs C++ language subcommands.

## Control flow
The command interpreter instantiates `CommandObjectCPlusPlus` through the C++ runtime plugin callback. The multiword command dispatches to `CommandObjectCPlusPlusDemangle` when the user selects the demangle subcommand.

## Dependencies
The header depends on `CommandObjectMultiword` and `CommandObjectParsed` from LLDB's interpreter subsystem.

## Integration points
These declarations are consumed by `CPPLanguageRuntime.cpp` during plugin registration and by the command implementation file.

## Risks
The header exposes only the demangle command today. Future command additions should preserve the multiword command's role as the stable entry point.

## Test/Build Signals
Compilation of `CommandObjectCPlusPlus.cpp` validates the declarations. Command interpreter tests should verify command registration and demangle command execution.
