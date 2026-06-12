# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/CPlusPlus/CommandObjectCPlusPlus.cpp

## Purpose
Implements C++ runtime-related LLDB commands, currently the `language cplusplus demangle` command and the containing `language cplusplus` multiword command.

## Important APIs and Data Structures
`CommandObjectCPlusPlusDemangle` derives from `CommandObjectParsed` and implements `DoExecute`. `CommandObjectCPlusPlus` derives from `CommandObjectMultiword` and installs the `demangle` subcommand. `Mangled::GetDemangledName` is the key API used for demangling.

## Control flow
The `demangle` command checks that at least one argument is present, then iterates over each argument, wraps it in `Mangled`, requests the demangled name, and appends successful results to the command output. Any argument that does not demangle emits an error and marks the command failed. The multiword command constructor loads the subcommand into the interpreter.

## Dependencies
The file depends on LLDB's command interpreter, `Args`, `CommandReturnObject`, and `Mangled` utility classes.

## Integration points
`CPPLanguageRuntime::Initialize` registers `CommandObjectCPlusPlus` as the command callback for the C++ language runtime plugin, exposing this command under LLDB's language command namespace.

## Risks
The command treats any non-demangling input as a command error, even if earlier arguments succeeded. It does not attempt partial demangling inside larger strings.

## Test/Build Signals
Tests should invoke `language cplusplus demangle` with valid Itanium C++ symbols, multiple symbols, missing arguments, and invalid names. Build coverage is through the C++ runtime plugin.
