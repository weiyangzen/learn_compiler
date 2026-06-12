# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_or_jmp32_k.c

## Purpose
This file is a focused regression test for ALU32 bit operations followed by branches on an unknown value. It checks that the verifier preserves enough range information through `AND`, `OR`, subtraction, and signed comparisons to reject unsafe memory access.

## Important APIs/Data Structures
The source has one naked socket program with `__failure` and an expected `R0 invalid mem access 'scalar'` diagnostic. It uses only registers and inline assembly; there are no maps, helpers, or external data structures.

## Control Flow
The program initializes `r0`, performs division, constructs a 32-bit mask in `w1`, applies `w0 &= w1` and `w0 |= 2`, then branches through several labels based on exact and signed comparisons. One path sets `r0 = 5` and stores through `r0 - 8`, intentionally treating a scalar as a pointer.

## Dependencies
The test depends on verifier ALU32 range tracking, signed branch refinement, and scalar-versus-pointer memory access checks.

## Integration Points
It integrates as a single converted verifier socket test. The selftest harness expects verification failure, not runtime execution.

## Risks
The arithmetic constants encode the precise path feasibility. Changing them may make the unsafe label unreachable or reachable for different reasons, weakening the test.

## Test/Build Signals
The expected signal is verifier rejection with `R0 invalid mem access 'scalar'`. Successful verification would indicate an unsound range proof or missed scalar memory access.
