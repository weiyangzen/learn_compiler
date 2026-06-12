# Research: sources/linux/tools/testing/selftests/bpf/disasm_helpers.h

## Purpose
Declares the one-instruction disassembly helper.

## Important APIs/data structures
Forward-declares `struct bpf_insn` and declares `disasm_insn()`.

## Control flow
Header only.

## Dependencies
Includes stdlib for `size_t`.

## Integration points
Lightweight include for tests that do not need the full disassembler callback interface.

## Risks
Callers must provide a valid buffer and enough instruction bytes for wide-immediate cases.

## Test/build signals
Compile/link success with `disasm_helpers.c`.
