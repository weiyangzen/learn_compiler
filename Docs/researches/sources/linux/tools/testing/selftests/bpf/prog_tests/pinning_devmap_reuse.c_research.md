# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/pinning_devmap_reuse.c

## Purpose
This test verifies devmap pin reuse and rejects reuse when pinned paths are swapped to incompatible locations.

## Important APIs/data structures
- `test_pinning_devmap_reuse()` uses `test_pinning_devmap.skel.h` and fixed bpffs pin paths `/sys/fs/bpf/pinmap1` and `/sys/fs/bpf/pinmap2`.
- Uses `renameat2(..., RENAME_EXCHANGE)` to atomically swap pinned map paths.

## Control flow
The test loads the skeleton once to create pinned maps, loads it again to reuse the existing pins, destroys the first skeleton to prove pin references keep maps alive, swaps the two pin paths, and then attempts another load. The final load is expected to fail because each map name now points at the wrong pinned devmap.

## Dependencies
Requires bpffs access, kernel `renameat2` with `RENAME_EXCHANGE`, and the generated `test_pinning_devmap` skeleton.

## Integration points
The BPF object's pinning metadata drives map creation/reuse. The test interacts directly with bpffs paths and libbpf skeleton open/load behavior.

## Risks
Fixed global pin paths can collide with stale state. Systems lacking `renameat2(RENAME_EXCHANGE)` support will fail. Cleanup must unlink both pins after success or failure.

## Test/build signals
Pass requires the first two skeleton loads to succeed, the path exchange to succeed, and the third skeleton load to return an error pointer.
