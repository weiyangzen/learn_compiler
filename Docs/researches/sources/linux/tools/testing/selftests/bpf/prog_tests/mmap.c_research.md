# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/mmap.c

## Purpose
Comprehensively tests mmap behavior for BPF array and data-section maps, including read-only maps, BSS sharing, map freeze interaction, mmap refcounting, and advanced fixed remapping.

## Important APIs/data structures
Uses `test_mmap.skel.h`, `mmap`, `munmap`, `mprotect`, `bpf_map_freeze`, `bpf_map_get_info_by_fd`, `bpf_map_get_fd_by_id`, and `bpf_map_get_next_id`. `struct map_data` models at least four pages of `__u64` values.

## Control flow
The test sizes maps to page boundaries, verifies a read-only map rejects write mmap but allows read mmap, mmaps BSS and data maps read/write, attaches the skeleton, writes BSS and map values, and checks BPF-updated outputs. It verifies freeze fails while writable mappings exist, remaps data read-only, confirms write/exec protections fail, loops map/unmap for refcounts, freezes successfully, and then validates data still updates. It also tests fixed partial/unmapped/remapped windows and verifies an active mmap keeps the map alive after skeleton destroy until final unmap.

## Dependencies
Requires mmapable BPF map support, page-size alignment, generated skeleton, and raw tracepoint attachment in the BPF object.

## Integration points
Targets BPF map VM operations, map freeze, BSS/data section synchronization, and map lifetime via active VMAs.

## Risks
Pointer arithmetic on `void *` relies on compiler extension. RCU polling for map disappearance is timing-sensitive. Fixed mappings can fail if address constraints differ unexpectedly.

## Test/build signals
Passing signals are expected mmap/mprotect/freeze successes and failures, correct propagated values, map availability while an mmap exists, and map ID disappearance after final unmap and grace period.
