# Research: sources/linux/tools/lib/bpf/skel_internal.h

## Purpose
Supplies inline support routines for auto-generated libbpf light skeleton headers (`*.lskel.h`) in both user-space and kernel preload contexts.

## Important APIs/Data Structures
Defines `struct bpf_map_desc`, `struct bpf_prog_desc`, `struct bpf_loader_ctx`, and `struct bpf_load_and_run_opts`. Helper APIs wrap `bpf()` commands: `skel_map_create`, `skel_map_update_elem`, `skel_map_delete_elem`, `skel_map_get_fd_by_id`, `skel_raw_tracepoint_open`, `skel_link_create`, `skel_obj_get_info_by_fd`, `skel_map_freeze`, and `bpf_load_and_run`. Allocation helpers differ for `__KERNEL__` and user space.

## Control Flow
Generated skeletons prepare map data with `skel_prep_map_data`, call `bpf_load_and_run`, then finalize map data by either remapping user-space array map memory or resolving kernel map values. `bpf_load_and_run` creates a loader array map, stores loader data, freezes and verifies it in user space, loads a sleepable syscall BPF loader program, runs it with `BPF_PROG_RUN`, and closes temporary fds.

## Dependencies
Uses BPF syscalls, `union bpf_attr`, `linux/keyctl.h`, mmap/syscall APIs, and kernel memory/map APIs under `__KERNEL__`.

## Integration Points
Included by generated skeletons from bpftool light skeleton generation. It bridges generated C data descriptors to kernel BPF loader programs.

## Risks
The file states descriptor layout is feature dependent and unstable. `MAP_FIXED` remapping, fd lifetime assumptions, kernel/user allocation differences, and error propagation through `errstr` are sensitive. `skel_closenz` ignores fd 0.

## Test/Build Signals
Builds need both kernel and user-space configurations. Tests should validate loader map creation/update/freeze, signed loader execution errors, map data remapping, signature/keyring paths, and generated skeleton compatibility.
