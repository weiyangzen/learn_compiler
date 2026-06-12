# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_obj_pinning.c

## Purpose

This file tests BPF object pinning and lookup through absolute paths, relative paths, directory-fd-relative paths, and detached bpffs mounts created with the new mount API.

## Important APIs/data structures

- Mount syscalls wrapped locally: `fsopen`, `fsconfig`, `fsmount`, and an unused `move_mount` wrapper.
- BPF object APIs: `bpf_obj_pin_opts()`, `bpf_obj_get_opts()`, `bpf_obj_pin()`, `bpf_obj_get()`, and `bpf_map_create()`.
- `enum path_kind` distinguishes absolute string paths, cwd-relative paths, and `BPF_F_PATH_FD` directory-fd-relative paths.
- Map APIs verify pinned and retrieved fds refer to the same underlying map through update/lookup.

## Control flow

`test_bpf_obj_pinning()` runs a detached mount subtest and three mounted bpffs path-mode subtests. `bpf_obj_pinning_detached()` creates an unmounted bpffs instance with `fsopen`, materializes it with `fsconfig(FSCONFIG_CMD_CREATE)`, gets an `O_PATH` mount fd with `fsmount`, creates an array map, pins it into the detached bpffs using `BPF_F_PATH_FD`, retrieves it by the same detached mount fd, and confirms values written through one map fd are visible through the other.

For mounted bpffs, `bpf_obj_pinning_mounted()` creates a map and calls `validate_pin()` and `validate_get()`. `validate_pin()` pins using the requested path mode and retrieves by absolute path. `validate_get()` pins by absolute path and retrieves using the requested path mode. Both update one fd and read from the other.

## Dependencies

The file depends on `test_progs.h`, `bpf/btf.h`, `bpf/libbpf_internal.h`, Linux mount syscalls, `/sys/fs/bpf`, and kernel support for `BPF_F_PATH_FD` object operations. Detached mount testing requires the new mount API and permission to create a bpffs filesystem context.

## Integration points

The exported entrypoint is `test_bpf_obj_pinning()`. It directly exercises BPF syscall path semantics and libbpf option structs for pin/get, especially `bpf_obj_pin_opts` and `bpf_obj_get_opts`.

## Risks

Changing cwd to `/sys/fs/bpf` in relative-path tests must be restored correctly or later tests could run in the wrong directory. Subtests unlink shared names like `mounted_map`, so concurrent tests using the same bpffs path could conflict. Detached mount support and permissions vary across environments, making this sensitive to kernel and runner configuration.

## Test/build signals

Build success requires mount syscall constants and libbpf option definitions. Runtime success requires map creation, successful pin/get in each path mode, matching map values across original and retrieved fds, and clean fd closure plus bpffs unlink cleanup.
