# Research: sources/llvm-project/lldb/examples/python/gdb_disassemble.py

## Purpose
This module adds a simple `gdb-disassemble` command that prints current function or symbol instructions in a GDB-like format showing function-relative offsets, load addresses, mnemonics, operands, and comments.

## Important APIs/Data Structures
`disassemble(debugger, command, result, dict)` reads the implicit `lldb.frame`, selects `frame.function.instructions` or `frame.symbol.instructions`, and formats each instruction. `__lldb_init_module` registers the command.

## Control Flow
At invocation, the command checks whether the selected frame has a function; otherwise it tries a symbol. It records the function/symbol start address and name, iterates instructions, computes each instruction offset from the start, and prints formatted lines. Comments are appended when present.

## Dependencies
The file depends on LLDB's convenience globals (`lldb.frame`) and object properties such as `.function`, `.symbol`, `.instructions`, `.addr.load_addr`, `.mnemonic`, `.operands`, and `.comment`.

## Integration Points
The command is installed by `command script add -o -f gdb_disassemble.disassemble gdb-disassemble`. It is intended for interactive LLDB sessions with a selected frame.

## Risks
If the frame has neither a function nor a symbol, `instructions`, `start_addr`, and `name` are undefined and the command will fail. It prints to stdout rather than the LLDB result object, which can be less consistent for command scripting. It uses LLDB convenience globals rather than the passed execution context, making it harder to test and less explicit.

## Test/Build Signals
There are no tests. Manual validation is importing the script, stopping in a function, and running `gdb-disassemble` to compare output with LLDB's `disassemble`.
