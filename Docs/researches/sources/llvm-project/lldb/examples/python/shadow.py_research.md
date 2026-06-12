# Research: sources/llvm-project/lldb/examples/python/shadow.py

## Purpose
`shadow.py` installs an LLDB command named `shadow` that checks the selected stack frame for variables with the same name declared in nested lexical blocks.

## Important APIs and Data Structures
`check_shadow_command()` is decorated with `@lldb.command("shadow")`. It uses the current `SBExecutionContext` to get the process and selected frame. `shadow_dict` maps variable names to a list of `SBValue` declarations encountered while walking blocks. Each value's declaration is printed when a name appears more than once.

## Control Flow
The command first verifies that the process is stopped and the current frame is valid. It parses arguments with `shlex.split()` but does not yet use them. Starting at `frame.GetBlock()`, it walks parent blocks with `GetParent()`. For each block it calls `GetVariables(frame, True, True, True, 0)` to collect variables from that block, groups them by name, and then reports groups with more than one declaration. If none are found, it reports that no variables are shadowed.

## Dependencies
The file depends on `lldb` and `shlex`. It relies on debug information exposing lexical blocks and variable declarations.

## Integration Points
The `@lldb.command` decorator registers the command when the script is imported into LLDB. It integrates with `SBProcess`, `SBFrame`, `SBBlock`, `SBValueList`, and declaration metadata.

## Risks
One `print()` call for the shadowed-name heading omits `file=result`, so output can go to stdout rather than LLDB's result stream. The command does not support arguments despite parsing them. Variable collection includes arguments, locals, and statics as requested by the boolean flags, which may produce broader results than users expect. Without full debug info, shadowing can be missed.

## Test/Build Signals
No tests are included. A smoke test should stop in a function with nested scopes that redeclare a variable name, run `shadow`, and confirm declaration locations are listed. Another test should run in a frame without shadowing and verify the no-shadow message.
