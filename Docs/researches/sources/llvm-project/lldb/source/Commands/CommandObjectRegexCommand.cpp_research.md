# Research: sources/llvm-project/lldb/source/Commands/CommandObjectRegexCommand.cpp

## Purpose
Implements a reusable raw command object that rewrites user input with regular-expression captures and dispatches the resulting LLDB command. It backs regex aliases and command shortcuts.

## Important APIs/Data Structures
- `CommandObjectRegexCommand` derives from `CommandObjectRaw`.
- `Entry` pairs a `RegularExpression` with a replacement command string.
- `SubstituteVariables` expands `%0`, `%1`, and later capture references.
- `AddRegexCommand` appends validated regex/replacement entries.
- `HandleCompletion` delegates to common completion callbacks using a stored completion mask.

## Control Flow
Execution iterates registered entries in insertion order. The first regex that matches produces capture strings, the replacement command is expanded, optional alias expansion output is printed, and `CommandInterpreter::HandleCommand` executes the generated command with repeat-command forcing. If no regex matches, execution fails and emits either syntax help or a specific no-match error.

## Dependencies
Uses `CommandInterpreter`, `CommandReturnObject`, `RegularExpression`, `CompletionRequest`, `CommandCompletions`, and LLVM `Expected`/`StringError` error handling.

## Integration Points
Other command setup code can instantiate this class, add regex mappings, and plug it into the command interpreter as a removable or non-removable command. Completion behavior is generic and controlled by `m_completion_type_mask`.

## Risks
Replacement expansion fails if a `%N` reference exceeds the number of capture groups. Entry order matters because the first match wins. The generated command re-enters the command interpreter, so context and repeat-command behavior must be preserved by the caller and interpreter.

## Test/Build Signals
Tests should cover valid and invalid regex registration, capture substitution, literal percent handling, out-of-range replacement errors, no-match diagnostics, alias expansion printing, and completion callback invocation.
