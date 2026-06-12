# Research: sources/llvm-project/lldb/examples/python/memory.py

## Purpose
`memory.py` installs an LLDB command named `memfind` that searches a stopped process's memory for a user-specified byte sequence. The byte sequence is assembled from repeated integer options, and the search range is supplied as a start address plus either a size or an end address.

## Important APIs and Data Structures
`append_data_callback()` is an `optparse` callback that appends packed integer bytes to `parser.values.data` for signed and unsigned 8-, 16-, 32-, and 64-bit values. `create_memfind_options()` defines the command syntax and help text. `memfind_command()` is the LLDB command entry point; it parses the shell-style command string with `shlex.split()` and calls `memfind()`.

`memfind()` is the core API. It validates argument count, computes `start_addr` and `options.size`, checks that data was supplied, gets `target.process`, calls `SBProcess.ReadMemory()`, and scans the returned bytes for matches. `__lldb_init_module()` registers `memory.memfind_command` as `memfind`.

## Control Flow
The module first tries to import `lldb`, falling back to Darwin framework paths if `PYTHONPATH` is not set. When imported by LLDB, `__lldb_init_module()` sets the command docstring and registers the command. On command execution, options are parsed, the address range is normalized, memory is read once, and all occurrences are printed as absolute address plus range-relative offset.

## Dependencies
Runtime dependencies are `lldb`, `optparse`, `shlex`, `string`, `struct`, and the process being debugged. The import fallback also uses `platform`, `os`, `re`, `sys`, and `subprocess`.

## Integration Points
The command integrates with LLDB through `command script add`, `SBExecutionContext.target`, `SBTarget.process`, `SBProcess.ReadMemory`, `SBError`, and the command result stream. It is intended for embedded LLDB Python rather than direct execution.

## Risks
The code has Python 2 compatibility assumptions. `options.data` defaults to a string but receives bytes from `struct.pack()` in Python 3, and `ord(byte)` is invalid when iterating bytes. `string.find()` is obsolete in Python 3. The one-argument path checks `if options.size > 0` and then errors that `--size` must be specified, which looks inverted and can leave `end_addr` undefined when printing the searched range. Packed integer endianness uses native format, which may not match the target process byte order.

## Test/Build Signals
There are no tests. A practical LLDB smoke test is importing the script, confirming `"memfind" command installed`, stopping a process, and searching a small known range with `--uint8` or `--uint32`. Failure modes should include invalid range, no process, read-memory errors, and no matches.
