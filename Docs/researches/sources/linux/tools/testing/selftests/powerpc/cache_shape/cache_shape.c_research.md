# Research: sources/linux/tools/testing/selftests/powerpc/cache_shape/cache_shape.c

## Purpose
Validates PowerPC cache geometry values exported in the auxiliary vector, including L1I, L1D, L2, and L3 cache size/geometry tags.

## Important APIs/Data Structures
Defines local auxv tag constants, `print_size`, `print_geo`, `test_cache_shape`, and `main`; reads auxv entries through libc/ELF mechanisms and uses the PowerPC harness.

## Control Flow
`test_cache_shape` opens/reads auxv-style data, locates cache shape entries, prints decoded sizes and line/associativity geometry, and treats missing or malformed data as failure.

## Dependencies
Depends on ELF aux vector definitions, file/stat APIs, wait headers, libc, and `utils.h`.

## Integration Points
Integrated as the `cache_shape` selftest under the PowerPC suite, checking the kernel-userspace ABI for cache topology hints.

## Risks
Hardware without some cache levels may legitimately lack tags; validation must distinguish absent optional caches from malformed entries.

## Test/Build Signals
Pass is a harness success with printed cache details. Build failures indicate missing auxv constants or harness setup.
