# Research: sources/linux/tools/testing/selftests/mm/mremap_dontunmap.c

## Purpose
This test validates `mremap(..., MREMAP_DONTUNMAP)` semantics. It ensures page tables move to a destination while the source VMA remains mapped, with source PTEs cleared for anonymous memory and shared backing still visible for shmem.

## Important APIs/data structures
The file uses `mmap()`, `mremap()`, `munmap()`, `memfd_create()`, `ftruncate()`, and `memcmp()` against a reusable `page_buffer`. Global `page_size` and `page_buffer` support page-aligned validation. `BUG_ON()` provides fatal diagnostics and dumps maps.

## Control flow
`main()` probes kernel support with a one-page `MREMAP_DONTUNMAP` operation, then runs five scenarios. The tests cover anonymous moves to any address, shmem moves, fixed-destination moves, partial moves from a larger mapping, and overwriting only part of a destination mapping.

## Dependencies
It depends on Linux `MREMAP_DONTUNMAP`, `MREMAP_FIXED`, and `MREMAP_MAYMOVE` behavior. The shmem case depends on `memfd_create()` and may return early on older kernels that reject DONTUNMAP for shmem with `EINVAL`.

## Integration points
This is a standalone kselftest binary. It complements broader `mremap_test.c` coverage by focusing on the source-preserving DONTUNMAP flag and data visibility after moving PTEs.

## Risks
The support probe calls `ksft_finished()` without a planned skip if unsupported, so runner interpretation depends on kselftest behavior. The test assumes anonymous source pages read as zero after PTE removal. Fixed remap paths intentionally overwrite existing mappings.

## Test/build signals
When supported, the plan has five tests. Passing results are emitted by each scenario after destination contents, source contents, and retained destination tail data match expectations.
