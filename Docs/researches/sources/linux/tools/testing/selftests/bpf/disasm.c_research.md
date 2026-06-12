# Research: sources/linux/tools/testing/selftests/bpf/disasm.c

## Purpose
Implements textual disassembly of classic BPF instruction structures for verifier/test diagnostics.

## Important APIs/data structures
Exports `print_bpf_insn()` and `func_id_name()`. Uses mapping tables for helper function names, instruction classes, ALU ops, atomics, load/store sizes, jumps, signed division/modulo, movsx, and address-space casts.

## Control flow
`print_bpf_insn()` classifies an instruction by opcode class and prints a formatted line through callbacks. It handles ALU, endian/bswap, jumps/calls/exits, loads/stores, atomics, wide immediates, pseudo calls, kfuncs, and optional pointer leak suppression via callbacks.

## Dependencies
Includes Linux BPF instruction definitions and `disasm.h`.

## Integration points
Used by selftest helpers to turn `struct bpf_insn` arrays into stable readable strings.

## Risks
Must stay current with new BPF opcodes and pseudo encodings. Formatting changes can affect tests that compare disassembly output.

## Test/build signals
Disassembler tests or consumers should produce expected instruction strings for representative opcodes.
