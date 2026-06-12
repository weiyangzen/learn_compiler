# Research: sources/linux/tools/testing/selftests/bpf/disasm.h

## Purpose
Declares BPF disassembler callbacks, mapping arrays, and the instruction print API.

## Important APIs/data structures
Defines callback typedefs for printing, call reverse mapping, and immediate formatting; `struct bpf_insn_cbs`; extern string tables; and `print_bpf_insn()`.

## Control flow
Header only; callbacks supplied by the caller control output destination and optional symbolization.

## Dependencies
Includes Linux BPF, kernel utility macros, stdio, and string headers.

## Integration points
Public interface for `disasm.c` and `disasm_helpers.c`.

## Risks
Callback contracts must match implementation expectations; null callbacks are only valid where implementation checks them.

## Test/build signals
Compile/link success for disassembly consumers.
