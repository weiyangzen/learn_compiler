# Research: sources/llvm-project/lldb/include/lldb/Interpreter/CommandObject.h

## Purpose
Declares the base class hierarchy for executable LLDB commands.

## Important APIs and Data Structures
`CommandObject` stores command name/help/syntax/flags, argument metadata, override callbacks, execution context, option access, help formatting, completion handling, requirement checks, repeat command support, and subcommand hooks. `CommandObjectParsed` parses arguments into `Args`; `CommandObjectRaw` passes raw strings to subclasses.

## Control Flow
The interpreter resolves a command object, calls `Execute`, the base path checks requirements and parses options where appropriate, then subclass `DoExecute` implements behavior. Completion and help use the same command metadata.

## Dependencies
Depends on command completions, options, execution context, args, completion request, string lists, flags, maps, memory, and LLDB command typedefs.

## Integration Points
All built-in, user, alias, multiword, and scripted commands integrate through this contract.

## Risks
Command flags and requirement checks protect target/process/thread/frame assumptions. Mistakes can let commands run against invalid contexts or hide valid dummy-target use. Raw versus parsed command selection also affects quoting and completion.

## Test/Build Signals
Build signals come from compiling LLDB's Interpreter library and commands. Runtime coverage is usually through command interpreter tests, API tests that issue commands, completion/help tests, and scripted-interface tests where the declarations are implemented by a ScriptInterpreter backend.
