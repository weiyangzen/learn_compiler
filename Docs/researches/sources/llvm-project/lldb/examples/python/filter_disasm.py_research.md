# Research: sources/llvm-project/lldb/examples/python/filter_disasm.py

## Purpose
This module adds `fdis`, an LLDB command that runs LLDB's built-in byte-disassembly command and pipes the output through an external filter program. It is intended for workflows where a post-processor decodes hidden/proprietary opcodes, especially RISC-V examples using `crustfilt`.

## Important APIs/Data Structures
`Program(list)` customizes string formatting for the command vector. The global `filter_program` defaults to `["crustfilt"]`. `fdis` handles subcommands `get`, `set <program...>`, and normal disassembly arguments. It uses `SBCommandReturnObject` for the internal `disassemble -b` result and `subprocess.run` to invoke the filter.

## Control Flow
When called with `get`, it prints the current filter program. With `set`, it replaces the global command vector. Otherwise, it invokes `disassemble -b <args>` through LLDB's command interpreter, aborts on LLDB errors, then sends stdout to the configured filter's stdin and returns the filter stdout to LLDB.

## Dependencies
The file depends on LLDB's Python API and the standard `subprocess` module. The default useful behavior depends on `crustfilt` being installed on `PATH`.

## Integration Points
`__lldb_init_module` registers `fdis` with `command script add -f filter_disasm.fdis fdis`. It integrates command-level LLDB disassembly with external command-line tools.

## Risks
Argument parsing uses `args.split(" ")`, so quoting and repeated spaces are not handled like a shell; `shlex.split` would be safer. External filter execution can fail, hang, or produce stderr that is ignored. Non-zero filter exits only produce a warning while still returning success. The internal command concatenates user input directly into a command string, inheriting LLDB command parsing quirks.

## Test/Build Signals
There are no automated tests. Manual validation can set the filter to `cat`, run `fdis` at a known frame/address, and confirm it matches `disassemble -b` output. Failure behavior can be checked by setting a nonexistent filter.
