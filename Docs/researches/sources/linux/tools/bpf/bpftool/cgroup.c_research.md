# Research: sources/linux/tools/bpf/bpftool/cgroup.c

## Purpose
This file implements `bpftool cgroup` commands for listing, tree-walking, attaching, and detaching BPF programs on cgroups. It supports normal and effective program queries and multiple cgroup attach types.

## Important APIs/Data Structures
`cgroup_attach_types` enumerates supported cgroup attach types. Global state includes `query_flags`, `btf_vmlinux`, and `btf_vmlinux_id`. Important helpers include `parse_attach_type()`, `show_bpf_prog()`, `count_attached_bpf_progs()`, `show_bpf_progs()`, `do_show()`, `do_show_tree()`, `do_attach()`, and `do_detach()`.

## Control Flow
`do_cgroup()` dispatches subcommands. `show/list` opens one cgroup path, checks for attached programs, loads kernel BTF if available, and queries each attach type. `tree` finds the cgroup v2 root if none is supplied and uses `nftw()` to visit directories, printing only cgroups with attached programs. `attach` parses cgroup path, attach type, program spec, and flags before calling `bpf_prog_attach()`. `detach` parses the same cgroup/type/program tuple and calls `bpf_prog_detach2()`.

## Dependencies
It depends on libbpf BPF syscall wrappers, BTF lookup, cgroup v2 filesystem paths, `/proc/mounts`, `nftw()`, and bpftool common parsing/output helpers. Kernel support for each attach type varies and is probed by query calls.

## Integration Points
The module plugs into bpftool through `do_cgroup()`. It uses global JSON/plain output settings and program parsing helpers from common bpftool code. BTF is used to render attach BTF names for BPF LSM/cgroup-style attachments when possible.

## Risks
Not all attach types are supported by all kernels; `EINVAL` is expected in some query paths. The fixed arrays for queried program IDs and flags hold 1024 entries, so very large attachment sets can be truncated by the kernel query contract. `tree` traversal can be expensive on large cgroup hierarchies and requires permissions to open cgroup directories.

## Test/Build Signals
Build depends on current libbpf attach-type string helpers and BPF attach constants. Runtime checks should cover `show`, `show effective`, `tree`, attach with `multi` or `override`, detach, JSON output, and unsupported attach-type handling without fatal batch-mode errors.
