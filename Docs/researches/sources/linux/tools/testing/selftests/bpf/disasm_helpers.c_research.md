# Research: sources/linux/tools/testing/selftests/bpf/disasm_helpers.c

## Purpose
Provides a convenience wrapper that disassembles one BPF instruction into a caller buffer.

## Important APIs/data structures
Defines `struct print_insn_context`, `print_insn_cb`, `print_call_cb`, and exported `disasm_insn(struct bpf_insn *insn, char *buf, size_t buf_sz)`.

## Control flow
`disasm_insn()` creates callback context, invokes `print_bpf_insn()`, and returns the next instruction pointer, advancing by two for 64-bit immediate load instructions.

## Dependencies
Includes libbpf BPF definitions and `disasm.h`.

## Integration points
Used by tests that need compact per-instruction string formatting without wiring callbacks each time.

## Risks
Buffer truncation is possible depending on callback formatting. Instruction advancement must match BPF wide-immediate encoding.

## Test/build signals
Expected disassembly string in the provided buffer and correct returned pointer advancement.
