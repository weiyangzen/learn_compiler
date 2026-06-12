# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/vector-length-128-3.c

## Purpose
Ensures the environment variable `GOMP_OPENACC_DIM=::128` does not override the backend's default warp-sized vector length when the compiler itself defaults to 32 lanes.

## Important APIs/Data Structures
Uses the standard `a`, `b`, `c` data set and a plain `#pragma acc parallel` region with a vector loop. The important external inputs are `GOMP_OPENACC_DIM` and `GOMP_DEBUG`.

## Control Flow
`main` performs the same elementwise sum as the other vector-length tests and checks all results. The distinctive behavior is the expected launch geometry rather than the arithmetic.

## Dependencies
NVIDIA target only, plus `-foffload=-fdump-tree-oaccloops`. The test relies on the documented or de facto behavior that runtime dimension environment variables do not supersede the compile-time default vector width in this case.

## Integration Points
Touches the contract between compiler-emitted kernel metadata and runtime environment overrides. It protects against a regression where the runtime would incorrectly force 128 vectors on a kernel emitted with 32.

## Risks
This is partly a policy test rather than pure semantics, so intentional changes to override precedence would require updating it. The run-time computation itself is too simple to reveal geometry issues without the dump/output checks.

## Test/Build Signals
Success requires correct arithmetic plus dump and debug evidence that the kernel remained `vectors=32` despite `GOMP_OPENACC_DIM=::128`.
