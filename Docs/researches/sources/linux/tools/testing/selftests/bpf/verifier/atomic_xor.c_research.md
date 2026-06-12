# Research: sources/linux/tools/testing/selftests/bpf/verifier/atomic_xor.c

## Purpose
This file validates atomic XOR operations with and without `BPF_FETCH`. It checks source-register clobber rules, old-value return semantics, memory update semantics, and 32-bit behavior.

## Important APIs/Data Structures
The cases use `BPF_ATOMIC_OP(..., BPF_XOR...)`, stack memory macros, conditional comparisons, and `.result = ACCEPT`. Constants `0x110`, `0x011`, and expected result `0x101` make the XOR behavior easy to inspect.

## Control Flow
The no-fetch case writes `0x110`, atomically XORs `0x011`, reloads the stack, and verifies the source register stayed `0x011`. Fetch cases verify that the source register receives the old value, the stack receives `0x101`, and `r0` remains unchanged until the final success return.

## Dependencies
The tests depend on atomic op encoding and verifier/runtime handling of source-register updates for fetch and non-fetch variants.

## Integration Points
This file is OR's XOR counterpart in the atomic verifier suite, providing operation-specific regression coverage for both interpreter and JIT execution.

## Risks
Because XOR toggles bits rather than monotonically setting them, it is useful for detecting implementations that accidentally perform OR/AND-like behavior. The 32-bit case also depends on correct upper-bit handling.

## Test/Build Signals
All cases should be accepted, with return-code checks catching wrong fetched value, wrong memory value, or register clobber regressions.
