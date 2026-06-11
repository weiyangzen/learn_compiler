# Research: sources/libbpf/src/skel_internal.h

Source group: `group-004758-d525f6d257c1`
Grouped report: `Docs/researches/groups/group-004758-d525f6d257c1_research.md`

## `sources/libbpf/src/skel_internal.h`
Purpose: shared support header for generated loader skeletons (`*.lskel.h`), abstracting kernel vs user-space allocation, map data staging, and minimal BPF syscalls used by loader programs.

- Important symbols: `struct bpf_map_desc`, `struct bpf_prog_desc`, `struct bpf_loader_ctx`, `struct bpf_load_and_run_opts`; helpers like `skel_map_create()`, `skel_map_update_elem()`, `skel_link_create()`, `bpf_load_and_run()`.
- Key logic/configuration: dual-mode implementation under `__KERNEL__`; `skel_prep_map_data()`/`skel_finalize_map_data()` differ significantly between kernel and user space; `BPF_SKEL_KERNEL` flag tells loader programs whether to use kernel or user memory access paths.
- Dependencies: BPF syscall ABI via `union bpf_attr`, platform syscall number `__NR_bpf`, mmap/syscall in user space, internal kernel BPF/map APIs in kernel mode.
- Integration role: this is the bootstrap layer used by generated skeleton loaders to create a temporary array map, load a syscall-type loader program, run it via `BPF_PROG_RUN`, and materialize final objects/maps.
- Risks: comments explicitly warn layouts are feature/version dependent; `MAP_FIXED` remap in `skel_finalize_map_data()` is delicate; `skel_closenz()` ignores fd `0`; `strncpy(attr.map_name, ...)` can silently truncate map names.
- Study notes: `bpf_load_and_run()` is the central sequence worth tracing end-to-end: create loader map -> populate/freeze/info -> load loader program -> test-run it with `bpf_loader_ctx`.
