# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/mem_map_linux.cpp

## Purpose
`mem_map_linux.cpp` implements the newer Linux `MemMapBase` backend using `mmap`, `munmap`, `mprotect`, `madvise`, and `mincore`.

## Important APIs/data structures
`mmapWrapper` centralizes Linux mapping flags, protections, MTE protection, and Android VMA naming. `MemMapLinux` implements mapping, unmapping, remapping, permission changes, page release/zeroing, and resident-page counting. `ReservedMemoryLinux` reserves no-access mappings and dispatches address subranges.

## Control flow
`mapImpl` maps and records base/capacity. `unmapImpl` adjusts full or edge-partial state then calls `munmap`. `remapImpl` maps at an exact address and reports a map error if the returned address differs. `releaseAndZeroPagesToOSImpl` loops over `MADV_DONTNEED` retrying `EAGAIN`, and explicitly zeroes if `madvise` fails. `getResidentPagesImpl` pages through `mincore` results.

## Dependencies
It is gated by `SCUDO_LINUX` and depends on Linux syscalls/libc, `mem_map_linux.h`, `common.h`, `internal_defs.h`, `linux.h`, `mutex.h`, `report_linux.h`, and `string_utils.h`.

## Integration points
Selected as `MemMapT` through `mem_map.h` on Linux. Used by allocator components that need precise memory reservation, remapping, page release, and stats.

## Risks
`MAP_FIXED` exact remaps can be destructive if address ranges are wrong. `mincore` can fail and returns `-1` after logging. Android VMA naming is conditional. The fallback zeroing path after failed `madvise` can be expensive.

## Test/build signals
Linux mapping tests, Android builds, MTE mapping builds, resident-page stats tests, and release-to-OS tests validate this implementation.
