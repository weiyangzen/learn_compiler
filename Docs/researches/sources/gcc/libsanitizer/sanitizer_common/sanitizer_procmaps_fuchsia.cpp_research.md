# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_procmaps_fuchsia.cpp

## Purpose
This file implements process-map enumeration on Fuchsia using Zircon process introspection instead of procfs. It gives the common sanitizer mapping interface a backend that can always query the current process through its self handle.

## Important APIs/Data Structures
`MemoryMappingLayout::Reset`, `Error`, and `Next` are the core APIs. The backend stores `zx_info_maps_t` entries in `data_.data` and translates `ZX_VM_PERM_*` flags into sanitizer protection bits.

## Control Flow
Construction ignores the cache flag and immediately calls `Reset`. `Reset` first asks `_zx_object_get_info` for the map count, then repeatedly resizes a vector and retries until the returned count and filled count stabilize; `Next` skips non-mapping entries and yields only `ZX_INFO_MAPS_TYPE_MAPPING` nodes.

## Dependencies
It depends on Zircon headers and syscalls, `sanitizer_common.h`, and the shared `MemoryMappedSegment` contract. It also uses sanitizer string helpers when copying mapping names into caller-provided buffers.

## Integration Points
This backend satisfies `MemoryMappingLayout` for any common runtime code that wants modules or raw mappings on Fuchsia. The produced start/end/offset/protection tuples can flow into `DumpListOfModules` and later symbolization stages.

## Risks
An empty `data_.data` vector is used as the error signal, so callers treat failed introspection as no usable mappings. Name copying truncates to the caller buffer and uses the Zircon map entry name directly, which may not always correspond to filesystem-backed modules.

## Test/Build Signals
The file is compiled only under `SANITIZER_FUCHSIA`. Successful runtime behavior is mainly visible through module dumps and symbolization working without procfs support.
