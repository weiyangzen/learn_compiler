# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/pinning.c

## Purpose
This test validates libbpf map pinning semantics: invalid pinning metadata rejection, automatic pin creation, pinned-map reuse, explicit pin/unpin operations, custom pin roots, parameter mismatch rollback, and reuse-fd pinning.

## Important APIs/data structures
- `get_map_id()` finds a map by name and returns its kernel map ID via `bpf_map_get_info_by_fd()`.
- `test_pinning()` drives all pinning scenarios against `test_pinning.bpf.o` and `test_pinning_invalid.bpf.o`.
- Uses `bpf_object__open_file()`, `bpf_object__load()`, `bpf_object__pin_maps()`, `bpf_object__unpin_maps()`, `bpf_map__pin()`, `bpf_map__set_pin_path()`, `bpf_map__pin_path()`, and `bpf_map__reuse_fd()`.

## Control flow
The test first confirms the invalid object fails open with `-EINVAL`. It then loads the valid object and verifies only maps marked for pinning appear under `/sys/fs/bpf`. It records the pinned map ID, reloads the object, and verifies the same pinned map is reused. It checks re-pinning to the same path is a no-op, pinning to a different path fails, unpin/pin-all works, and map pin paths are reported and changeable. A later load intentionally reuses a pin path with incompatible map parameters and expects `-EINVAL` while ensuring temporary pins were cleaned up. The final phases validate custom `pin_root_path` and manual `bpf_map_create()` plus `bpf_map__reuse_fd()` with a custom pin path.

## Dependencies
Requires bpffs mounted at `/sys/fs/bpf`, permission to create/unlink pinned maps and directories, the two BPF object files, and libbpf map-pinning support.

## Integration points
This is a direct libbpf object API test rather than skeleton-based. It creates observable bpffs paths (`/sys/fs/bpf/pinmap`, custom paths, and no-pin paths) and cleans them at the end.

## Risks
The test mutates global bpffs paths with fixed names, so collisions with stale pins or parallel tests can cause false failures. Cleanup must unlink all paths even after partial failures. Map IDs are kernel-global and only meaningful while the pinned map persists.

## Test/build signals
Pass signals include invalid open returning `-EINVAL`, expected `stat()` results for pin/no-pin paths, identical map IDs across reuse, expected failure for incompatible reuse, and successful custom-root/reuse-fd pinning.
