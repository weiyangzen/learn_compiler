# Research: sources/llvm-project/lldb/examples/customization/pwd-cd-and-system/utils.py

## Purpose
Provides LLDB Python utility commands for changing the debugger process working directory and running shell commands.

## Important APIs/Data Structures
- `Holder` stores the previous directory for `cd -` behavior.
- `chdir(debugger, args, result, dict)` implements directory changes.
- `system(debugger, command_line, result, dict)` executes a command via `subprocess.Popen`.

## Control Flow
`chdir` trims arguments, defaults to home, handles `-` by swapping to the previous directory, updates the previous directory, calls `os.chdir`, and prints the new path. `system` tokenizes with `shlex.split`, runs the command with captured stdout/stderr, prints outputs and return code.

## Dependencies
Uses Python `os`, `shlex`, and `subprocess`. Callback signatures follow LLDB Python command conventions.

## Integration Points
Loaded as LLDB customization commands to mimic shell-like `cd`, `pwd`-adjacent behavior, and command execution from an LLDB session.

## Risks
`system` does not run through a shell despite the docstring saying subshell, so shell builtins, redirection, and pipes will not work unless invoked explicitly. Captured output is bytes in Python 3 and printed directly. `chdir` can raise if the destination is invalid except for the explicit `cd -` missing-history case.

## Test/Build Signals
Runtime signals include changing directories, `cd -` returning to the prior path, and command execution showing stdout/stderr plus return code.
