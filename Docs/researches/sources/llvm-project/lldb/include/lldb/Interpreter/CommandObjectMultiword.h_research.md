# Research: sources/llvm-project/lldb/include/lldb/Interpreter/CommandObjectMultiword.h

## Purpose
Declares command containers and proxy commands for multiword LLDB commands.

## Important APIs and Data Structures
`CommandObjectMultiword` owns a subcommand map, supports subcommand lookup/loading/removal, help generation, completion, execution dispatch, and removable user subcommands. `CommandObjectProxy` forwards command behavior to another command object selected dynamically.

## Control Flow
The interpreter executes the first word as a multiword command, which parses the next word, resolves a subcommand, and dispatches execution or help/completion. Proxy commands resolve their underlying command at use time.

## Dependencies
Depends on `CommandObject`, command maps, string lists, completion requests, and LLVM error support.

## Integration Points
Used by command families such as `breakpoint`, `thread`, `settings`, and user-defined multiword command trees.

## Risks
Ambiguous subcommand matching, replacement/removal rules, and help text generation can affect CLI usability. Proxy lifetimes must avoid dangling command references.

## Test/Build Signals
Build signals come from compiling LLDB's Interpreter library and commands. Runtime coverage is usually through command interpreter tests, API tests that issue commands, completion/help tests, and scripted-interface tests where the declarations are implemented by a ScriptInterpreter backend.
