# Research: sources/linux/tools/testing/selftests/bpf/verifier/atomic_or.c

## Purpose
This file validates atomic OR operations with and without the `BPF_FETCH` flag. It checks 64-bit update semantics, 32-bit fetch behavior, preservation of unrelated registers, and zero-extension of 32-bit fetched values.

## Important APIs/Data Structures
The cases use `BPF_ATOMIC_OP(..., BPF_OR...)`, stack stores/loads, 32-bit and 64-bit ALU moves, conditional jumps, `.result = ACCEPT`, and explicit return-code checks.

## Control Flow
The no-fetch case stores `0x110`, ORs `0x011`, reloads the stack, and confirms the source register was not clobbered. Fetch cases additionally verify that the source register receives the old value, memory receives the ORed value, and `r0` remains intact across the atomic operation.

## Dependencies
The file depends on atomic instruction encoding, stack slot value tracking, and runtime/JIT correctness for source-register clobbering behavior.

## Integration Points
It complements the broader atomic fetch matrix by giving explicit regression coverage for OR-specific behavior, especially historical JIT concerns about preserving `r0`.

## Risks
The subtle risk is 32-bit fetch zero-extension: old upper bits must not remain visible after a `BPF_W` fetch. JIT backends can also mishandle register preservation even if verifier acceptance is correct.

## Test/Build Signals
All cases should be accepted. Failure return codes distinguish wrong memory update, wrong fetched old value, or unexpected clobbering of `r0`/source registers.
