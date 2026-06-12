# Research: sources/linux/tools/testing/selftests/bpf/verifier/atomic_xchg.c

## Purpose
This file provides smoke coverage for atomic exchange operations. It ensures `BPF_XCHG` replaces stack memory and returns the previous value through the source register for both 64-bit and 32-bit widths.

## Important APIs/Data Structures
The tests use `BPF_ATOMIC_OP(BPF_DW, BPF_XCHG, ...)` and `BPF_ATOMIC_OP(BPF_W, BPF_XCHG, ...)`, along with stack stores, reloads, 32-bit comparisons, 64-bit comparisons, and `.result = ACCEPT`.

## Control Flow
Each test stores `3`, exchanges it with `4`, checks that the source register now contains the old value `3`, reloads memory, checks that memory contains `4`, and exits `0` on success.

## Dependencies
The file relies on the verifier test framework and the architecture/runtime implementation of atomic exchange. It has no map, helper, or program-type dependency.

## Integration Points
The cases are basic positive coverage for atomic exchange and help isolate failures from the larger generic atomic-fetch matrix.

## Risks
The main risk is width handling: `BPF_W` exchange must operate on four bytes and use 32-bit comparison semantics, while `BPF_DW` operates on eight bytes. Backend JIT differences can appear here even if verifier logic accepts both.

## Test/Build Signals
Both cases must be accepted. Nonzero returns indicate either the old value was not returned correctly or the stack value was not replaced correctly.
