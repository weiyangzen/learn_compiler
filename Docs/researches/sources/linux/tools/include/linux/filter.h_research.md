# Research: sources/linux/tools/include/linux/filter.h

## Purpose
Defines BPF register aliases, stack size, and instruction-construction macros for Linux socket/eBPF filters.

## Important APIs/data structures
Register aliases `BPF_REG_ARG*`, `BPF_REG_CTX`, `BPF_REG_FP`, `MAX_BPF_STACK`, and macros for ALU, move, endian, load/store, atomic, jump, call, 64-bit immediate, map FD/value, relative call, and exit instructions.

## Control flow
Each macro expands to one or more `struct bpf_insn` initializers with opcode, destination/source registers, offset, and immediate fields filled according to the BPF encoding.

## Dependencies
Includes `linux/bpf.h` for opcode constants, register numbers, and `struct bpf_insn`.

## Integration points
Used by tests and tools that assemble BPF programs in C source without a separate assembler.

## Risks
Macros do not validate verifier constraints, register lifetimes, or jump ranges. Multi-instruction immediate macros must remain adjacent in generated arrays.

## Test/build signals
Build BPF instruction arrays and load them through kernel verifier tests; inspect encodings for representative macro families.
