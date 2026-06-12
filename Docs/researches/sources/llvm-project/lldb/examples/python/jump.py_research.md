# Research: sources/llvm-project/lldb/examples/python/jump.py

## Purpose
This module implements a GDB-style `jump` command for LLDB that sets the selected frame's program counter to a line, function, file:line, relative line offset, or literal address.

## Important APIs/Data Structures
`parse_linespec(linespec, frame, result)` recognizes supported line specifications with regular expressions and resolves them by creating temporary breakpoints. `usage_string` provides command help. `jump(debugger, command, exe_ctx, result, internal_dict)` validates the current execution context, resolves addresses, handles ambiguity, and calls `frame.SetPC`.

## Control Flow
`jump` splits command arguments, validates debugger/target/process/thread/frame, and passes the first argument to `parse_linespec`. The resolver creates a breakpoint by current file line, relative line, file:line, address, or function name, collects all breakpoint location addresses, deletes the temporary breakpoint, and returns the address list. If multiple locations exist, `jump` either uses a user-provided index or prints choices. With a single chosen address, it sets the selected frame PC to that load address.

## Dependencies
The file depends on LLDB Python APIs and `re`. Resolution relies on line-table information, symbol lookup, and breakpoint creation/deletion.

## Integration Points
`__lldb_init_module` registers `jump` with `command script add` and installs the usage string as the command doc. It is an interactive command for stopped processes.

## Risks
If `command == ""`, the code appends usage but does not return before `args[0]`, so an empty invocation can raise `IndexError`. `parse_linespec` returns `None` for some invalid line-table cases, but `jump` assumes `len(addresses)` is valid. Address regex only accepts lowercase hex digits. PC changes can put the inferior in an invalid execution state if the destination is unsafe for the current frame.

## Test/Build Signals
There are no automated tests. Manual validation should cover each supported linespec form, ambiguous function names, invalid line-table cases, and empty invocation. A stopped debug build with multiple functions and source lines is sufficient.
