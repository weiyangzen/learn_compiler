# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_may_goto_1.c

## Purpose
This file validates low-level encoding and verifier translation of the `may_goto` conditional jump instruction. It checks that no-op and offset variants collapse or expand into the expected xlated instruction sequences on supported architectures.

## Important APIs/Data Structures
The source uses raw `BPF_RAW_INSN(BPF_JMP | BPF_JCOND, ...)` encodings through `__imm_insn`, `SEC("raw_tp")`, `__arch_x86_64`, `__arch_s390x`, `__arch_arm64`, and `__xlated` expectations. It depends on constants from `filter.h`.

## Control Flow
`may_goto_simple` emits two offset-zero may-gotos around a return. `may_goto_batch_0` emits multiple offset-zero instructions that should be optimized away. `may_goto_batch_1` mixes offsets 2, 1, and 0. `may_goto_batch_2` validates the more complex translation that uses `r11`, stack storage, an unknown call marker, and a bounded counter-like sequence.

## Dependencies
The test depends on CPU and verifier support for the may-goto instruction, raw instruction relocation, and architecture-specific xlated-output matching.

## Integration Points
It integrates with the verifier selftest harness through xlated instruction expectations rather than only pass/fail. The raw tracepoint section provides a minimal attach type for instruction translation tests.

## Risks
Instruction translation and disassembly formatting are fragile test surfaces. If the verifier or JIT changes how may-goto is lowered, the `__xlated` expectations may need updates even if semantics remain valid.

## Test/Build Signals
All four programs should load successfully on the annotated architectures. The strongest signal is exact xlated output matching, especially the `may_goto_batch_2` sequence around `r11` and stack offsets.
