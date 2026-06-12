# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_bpffs.c

## Purpose
This file tests bpffs behavior for debug files and `renameat2()` semantics. It mounts two bpffs instances under a temporary tmpfs, reads debug entries, pins a BPF map, and verifies `RENAME_EXCHANGE` and `RENAME_NOREPLACE` behavior across directories and pinned BPF objects.

## Important APIs/data structures
`TDIR` is the temporary mount root `/tmp/test_bpffs_testdir`. `read_iter()` scans a debug file for the substring `"iter"`. `fn()` performs namespace/mount setup, creates directories, mounts bpffs, creates an array map through `bpf_map_create()`, pins it with `bpf_obj_pin()`, and uses `stat()`, `access()`, and `renameat2()`.

## Control flow
`test_test_bpffs()` forks a child and waits for its exit status. The child `fn()` unshares the mount namespace, makes mounts private, creates and mounts tmpfs at `TDIR`, creates `fs1` and `fs2`, mounts bpffs on both, reads `maps.debug` and `progs.debug`, creates directories, pins a map at `fs1/c`, exchanges directories `a` and `b`, exchanges pinned map `c` with directory `b`, verifies expected inode/path results, verifies `RENAME_NOREPLACE` fails when target exists, then unmounts/removes paths and exits with the error code.

## Dependencies
The test depends on mount namespace support, tmpfs, bpffs, `renameat2()` with `RENAME_EXCHANGE` and `RENAME_NOREPLACE`, BPF map creation, and permissions to mount and pin maps. It includes standard mount/stat headers and `test_progs.h`.

## Integration points
It integrates VFS rename behavior with bpffs pinned objects and debug files. Forking isolates mount namespace changes and reports the child result to the selftest harness through exit status.

## Risks
The test uses a fixed `/tmp` directory and attempts cleanup on all exits, but stale mounts or permission failures can cause noisy failures. `read_iter()` searches for a simple string in debug output, so debug file content changes could affect it. The child calls `exit(err)`, so negative errors may be truncated in process status.

## Test/build signals
Passing requires successful mount namespace setup, bpffs mounts, debug file reads, map creation/pin, correct inode preservation after exchanges, `RENAME_NOREPLACE` failure, and zero child exit status. Runtime requires mount privileges.
