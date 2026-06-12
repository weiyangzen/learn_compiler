# Research: sources/llvm-project/lldb/examples/python/fzf_history.py

## Purpose
This module provides the LLDB command `fzf_history`, which lets users fuzzy-search LLDB command history with `fzf` and then either paste or execute the selected command.

## Important APIs/Data Structures
The command is registered with the `@lldb.command()` decorator. `_load_persisted_history` reads `~/.lldb/lldb-widehistory`, decodes octal escape sequences, and drops the history header. `_load_session_history` invokes `session history` through `SBCommandInterpreter`. `_load_history` merges, reverses, strips, filters, and de-duplicates commands.

On Darwin, `_handle_command` attempts to paste through AppleScript after copying the selected command to the pasteboard. On non-Darwin systems, the command writes the selection to a temp file and executes it directly through `debugger.HandleCommand`.

## Control Flow
`fzf_history` checks for the persistent history file, builds the search input, and branches by platform. Non-Darwin runs `fzf` with an enter binding that writes the selected line to a temp file, then reads and executes it. Darwin snapshots the pasteboard, runs `fzf` with a `pbcopy` binding, compares the selected command to the snapshot, attempts paste-or-execute, and restores the pasteboard.

## Dependencies
The file depends on LLDB, `fzf`, and standard modules. Darwin behavior also depends on `pbpaste`, `pbcopy`, and `osascript` accessibility permissions. The persisted history format is LLDB-specific.

## Integration Points
The command integrates with LLDB through the decorator API, `session history`, and `debugger.HandleCommand`. It integrates with the user's terminal and OS clipboard to make selection feel like interactive command-line recall.

## Risks
Non-Darwin `NamedTemporaryFile("r")` is opened read-only before `fzf`'s shell binding writes to the path, which can be platform-sensitive. Commands selected on non-Darwin execute immediately instead of being inserted for editing. The `fzf` binding embeds file paths and queries directly in command arguments. Darwin paste behavior depends on GUI accessibility permissions and temporarily overwrites the pasteboard.

## Test/Build Signals
There are no automated tests. Manual checks include `_load_persisted_history` on a sample LLDB history file, `_load_session_history` in LLDB, running `fzf_history <query>`, and verifying selected commands are pasted/executed and duplicates are filtered.
