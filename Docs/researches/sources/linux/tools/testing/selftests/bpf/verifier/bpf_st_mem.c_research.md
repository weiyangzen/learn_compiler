# Research: sources/linux/tools/testing/selftests/bpf/verifier/bpf_st_mem.c

## Purpose
This file tests how immediate `BPF_ST_MEM` writes to stack memory affect verifier scalar knowledge. It covers nonzero immediates, zero immediates, zero writes through variable offsets, and sign tracking for negative immediate stack spills.

## Important APIs/Data Structures
The tests use `BPF_ST_MEM`, `BPF_LDX_MEM`, `BPF_FUNC_get_prandom_u32`, arithmetic on `r10` stack pointers, `BPF_PROG_TYPE_SK_LOOKUP`, `BPF_SK_LOOKUP`, `.runs = -1`, and one `VERBOSE_ACCEPT` case with expected verifier log text.

## Control Flow
The first cases store immediate values to the stack and reload them to prove the verifier tracks exact zero or nonzero scalar values. The variable-offset case constrains a random offset, stores zero through a computed stack pointer, and then reads a fixed byte that should still be known zero. The sign case checks signed comparison reasoning after spilling `-44`.

## Dependencies
The return-value range rules of `SK_LOOKUP` are intentionally used: if the verifier loses zero/range knowledge, program return validation would fail.

## Integration Points
This file connects stack write tracking to scalar range analysis, variable-offset memory updates, and program-type-specific return validation.

## Risks
Variable-offset stack writes are easy to over- or under-approximate. Overly conservative tracking can reject safe programs; overly broad zero marking can mask unsafe dataflow.

## Test/Build Signals
Expected signals are accepted SK_LOOKUP programs, no runtime runs for some cases, and a verbose verifier log showing `fp-8=-44` and the signed branch state for the negative immediate case.
