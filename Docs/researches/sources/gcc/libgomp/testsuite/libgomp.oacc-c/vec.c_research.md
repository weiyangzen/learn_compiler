# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c/vec.c

## Purpose
Regression/performance-oriented test that encourages SLP vectorization within an OpenACC kernel and then checks the offload tree dump for a vectorized long-long pattern.

## Important APIs/Data Structures
Uses two large aligned global arrays `p` and `p2`, both `32 * 1000` elements of `long long int`. The kernel is `#pragma acc parallel num_gangs(1) num_workers(1) vector_length(32)` with an inner `#pragma acc loop vector` over `j`; inside, manual pointer alignment and a scalar copy loop over `i` create a vectorizable memory-copy pattern.

## Control Flow
`main` enters the accelerator region, asserts both global arrays are 16-byte aligned, then repeats a nested loop that reads adjacent pairs from `p` and stores them to `p2`. It returns without checking values because the intended observable is the compiler dump, not the copy result.

## Dependencies
Depends on OpenACC offloading, tree SLP vectorization (`-ftree-slp-vectorize`), and `-foffload=-fdump-tree-slp1`. The file is skipped at `-O0` and when `ACC_MEM_SHARED=0` is absent.

## Integration Points
Connects ordinary GCC vectorization infrastructure with offloaded kernel generation. It checks that the offload compiler still recognizes and reports a vectorized pattern inside a device loop.

## Risks
Because there is no semantic validation of `p2`, a codegen bug that still emits the expected dump pattern could pass. Conversely, harmless dump-format changes can fail the final scan.

## Test/Build Signals
The main signal is the `dg-final` scan for `vector(2) long long unsigned int` in the `slp1` offload dump. Run-time alignment assertions add a smaller correctness check.
