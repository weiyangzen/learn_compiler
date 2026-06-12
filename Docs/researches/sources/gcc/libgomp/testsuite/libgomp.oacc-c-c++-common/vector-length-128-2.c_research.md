# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-length-128-2.c

## Purpose
Verifies that the global `-fopenacc-dim=::128` compile option supplies a default vector length of 128 even when the source code does not specify `vector_length`.

## Important APIs/Data Structures
Uses the same `a`, `b`, `c`, `n` array pattern as the direct-clause test, but the kernel is only `#pragma acc parallel` plus `#pragma acc loop vector`. Observability comes from the offload tree dump and `GOMP_DEBUG` launch output.

## Control Flow
`main` initializes the inputs, runs the vector loop computing `c[i]`, and validates the results on the host. The semantic difference from the direct-clause variant is entirely in how launch geometry is chosen.

## Dependencies
Requires an NVIDIA OpenACC target, `-fopenacc-dim=::128`, and the offload loop dump. It depends on the compiler honoring command-line dimension defaults during OpenACC lowering.

## Integration Points
Exercises the command-line dimension-default path rather than source-level clauses. This helps catch mismatches between user-specified defaults and emitted OpenACC kernel metadata.

## Risks
The test is vulnerable to changes in dump/debug formatting and to target-specific defaults. It also validates only the vector component, not gangs or workers.

## Test/Build Signals
The final checks are host-side arithmetic correctness plus regex matches proving the emitted kernel metadata and debug launch both use `vectors=128`.
