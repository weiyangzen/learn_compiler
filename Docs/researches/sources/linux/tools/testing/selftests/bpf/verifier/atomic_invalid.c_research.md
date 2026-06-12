# Research: sources/linux/tools/testing/selftests/bpf/verifier/atomic_invalid.c

## Purpose
This compact file verifies that atomic memory operations require a pointer destination. It rejects attempts to perform atomic updates through a scalar register for add, add-fetch, and/or/xor variants, exchange, and compare-exchange.

## Important APIs/Data Structures
The `__INVALID_ATOMIC_ACCESS_TEST(op)` macro generates repeated verifier cases. Each case initializes `r0` and `r1` as scalars, invokes `BPF_ATOMIC_OP(BPF_DW, op, BPF_REG_1, BPF_REG_0, -8)`, and expects a rejection.

## Control Flow
Every generated program follows the same path: set scalar values, issue an atomic operation using scalar `r1` as the base address, then attempt a normal exit. The verifier should reject before runtime because `r1` is not a memory pointer.

## Dependencies
The tests depend on atomic opcode constants and the verifier harness's exact rejection matching.

## Integration Points
This file is a baseline negative suite for the atomic verifier path. It ensures all atomic op families share the same destination pointer validation before operation-specific semantics run.

## Risks
The file intentionally duplicates add/add-fetch expansions, so report consumers should not mistake the duplication for broader coverage. It also assumes a common diagnostic string for all invalid scalar-base cases.

## Test/Build Signals
Each generated case must reject with `R1 invalid mem access 'scalar'`. Any acceptance indicates a severe verifier memory-safety regression for atomic instructions.
