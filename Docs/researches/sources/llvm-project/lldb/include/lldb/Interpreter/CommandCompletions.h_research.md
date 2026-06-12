# Research: sources/llvm-project/lldb/include/lldb/Interpreter/CommandCompletions.h

## Purpose
Declares shared completion callbacks and completion categories for LLDB commands.

## Important APIs and Data Structures
`CommandCompletions` provides completion-mask constants and static completion functions for files, directories, symbols, modules, settings, platforms, source files, architectures, variables, and related command arguments.

## Control Flow
A command declares a completion type in its option/argument metadata; completion handling dispatches to the matching static helper, which appends candidates to `CompletionRequest`.

## Dependencies
Depends on debugger, command interpreter, file specs, completion request/list utilities, and target/platform state.

## Integration Points
Used by `CommandObject`, option definitions, argument tables, and interactive IO handlers to produce tab completions.

## Risks
Completion helpers often touch filesystem and target state. They must be responsive, correctly quote paths, and avoid returning stale or context-invalid candidates.

## Test/Build Signals
Signals include command completion tests, interactive command tests, and command option metadata build coverage.
