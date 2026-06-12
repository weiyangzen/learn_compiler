# Research: sources/linux/tools/testing/selftests/bpf/verifier/basic_instr.c

## Purpose
This file exercises foundational ALU and move instruction behavior: arithmetic, 32-bit zero-extension, arithmetic right shifts, zero-distance shifts, invalid 64-bit endian conversion encoding, and `mov64` self-copy/copy semantics.

## Important APIs/Data Structures
The file uses `BPF_ALU32_*`, `BPF_ALU64_*`, `BPF_MOV32_IMM`, `BPF_MOV64_IMM`, `BPF_LD_IMM64`, `BPF_JMP*`, raw `struct bpf_insn` initialization for an invalid endian opcode, and `.retval` checks.

## Control Flow
Most cases compute a value in registers, compare against a known constant, and exit with a fixed return value. Shift-by-zero tests preserve a copy of the original value and compare after immediate or register shifts. Move tests add a known zero to a context pointer to validate that bounds remain usable.

## Dependencies
The tests rely on the verifier's scalar range tracking, ALU32 upper-bit clearing rules, instruction decoder validation, and scheduler-classifier program type for pointer arithmetic cases.

## Integration Points
This is core instruction semantics coverage. It feeds confidence into larger verifier tests that assume basic ALU and register-copy behavior is correct.

## Risks
JIT and interpreter differences are plausible for shifts, sign extension, and 32-bit arithmetic. The invalid endian encoding is also sensitive to opcode decoder changes.

## Test/Build Signals
Positive cases are accepted with expected return values such as `-3`, `1`, `0`, `43724`, or preserved shift results. The invalid 64-bit `BPF_END | BPF_TO_BE` case rejects with `unknown opcode df`.
