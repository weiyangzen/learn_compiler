# Research: sources/linux/arch/s390/kernel/dis.c

## Purpose
This file implements a built-in s390 disassembler used for fault reporting and function-code dumps.

## Important APIs/data structures
The disassembler is driven by `struct s390_operand`, `struct s390_insn`, `struct s390_opcode_offset`, the large `operands[]` and `formats[][]` tables, and opcode tables initialized through macros. Public-facing entry points are `find_insn()`, `show_code(struct pt_regs *regs)`, and `print_fn_code(unsigned char *code, unsigned long len)`. Internal helpers include `extract_operand()`, `print_insn()`, and `copy_from_regs()`.

## Control flow
`find_insn()` locates the correct opcode-table slice from the first opcode byte and then matches the opcode fragment. `print_insn()` decodes a matched instruction, extracts operands based on its format description, and prints symbolic register/displacement/immediate forms. `show_code()` snapshots bytes around a faulting PSW address from either user or kernel memory, finds a plausible disassembly start, then prints a short annotated instruction window around the fault. `print_fn_code()` sequentially disassembles an arbitrary code range.

## Dependencies
It depends on `asm/dis.h` for table initializers and instruction-length helpers, on ptrace/register helpers for fault-context decoding, on `copy_from_user`/`copy_from_kernel_nofault`, and on kallsyms/logging utilities for presentation.

## Integration points
This code is consumed by crash/oops reporting in `dumpstack.c` and by any other s390 debugging path that wants symbolic instruction output from raw bytes.

## Risks
Instruction decoding is table-driven and architecture-specific. A wrong format or operand descriptor can produce misleading diagnostics. The fault-context path must also carefully distinguish user and kernel memory when snapshotting bytes around a PSW address.

## Test/build signals
There are no direct tests here. Runtime validation comes from useful disassembly in oops output and from coherent decoding of known instruction streams through `print_fn_code()`.
