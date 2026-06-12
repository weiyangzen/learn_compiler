# Research: sources/linux/tools/testing/selftests/bpf/verifier/jset.c

## Purpose
This file tests 64-bit `BPF_JSET` behavior and verifier deductions. It covers functional bit-test jumps, immediate sign extension, known and unknown constant comparisons, half-known bitmasks, and range refinement.

## Important APIs/Data Structures
The cases use `BPF_JMP_REG(BPF_JSET, ...)`, `BPF_JMP_IMM(BPF_JSET, ...)`, packet direct-access macros, `BPF_FUNC_get_prandom_u32`, `.runs`, `.retvals`, `.data64`, `.prog_type`, `.result_unpriv`, and unaligned-access flags.

## Control Flow
The functional test reads packet data, checks selected bits by register and immediate masks, and returns `2` only when the expected branch path is followed. Constant and random-value tests place invalid reads behind branches to confirm the verifier can or cannot prove those branches dead. The range test combines masking and `JSET` to narrow scalar ranges.

## Dependencies
The file depends on packet test data injection, helper availability for random values, and verifier scalar tnum/range tracking for bit tests.

## Integration Points
It links bitwise branch semantics to dead-code pruning and memory safety. It is a companion to `jmp32.c`, but uses full 64-bit jump behavior.

## Risks
Immediate sign extension and partial-known masks are common sources of off-by-width verifier bugs. Unknown-value tests intentionally reject because both paths must be considered.

## Test/Build Signals
Expected signals include accepted functional and provably safe cases, rejected unknown unsafe branches with `!read_ok`, and correct multi-run return values for packet data combinations.
