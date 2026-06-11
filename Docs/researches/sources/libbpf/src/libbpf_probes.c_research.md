# Research: sources/libbpf/src/libbpf_probes.c

Source group: `group-004757-c53c2edb904d`
Grouped report: `Docs/researches/groups/group-004757-c53c2edb904d_research.md`

## `sources/libbpf/src/libbpf_probes.c`
- Purpose: runtime feature probing helpers for kernel BPF program types, map types, helpers, raw BTF loading, and kernel version derivation used by probing.
- Important symbols/configuration: `get_ubuntu_kernel_version()` and `get_debian_kernel_version()` compensate for distro kernels where `uname().release` does not match the kernel version expected by BPF verifier checks; `probe_prog_load()` builds minimal programs and sets required `bpf_prog_load_opts` for special program types; `probe_map_create()` creates representative maps, with special handling for local storage maps, ringbuf/user_ringbuf, struct_ops, arena, and map-in-map cases; `libbpf_probe_bpf_*` APIs wrap these probes for public use.
- Dependencies/integration: relies on public `bpf.h` syscall wrappers (`bpf_prog_load`, `bpf_map_create`, `bpf_btf_load`) plus internal helpers/macros from `libbpf_internal.h`, especially `LIBBPF_OPTS`, BTF encoding macros, and `libbpf_err`.
- Risks: probes are heuristic and sometimes interpret specific verifier messages (`exp_msg`, helper-error substrings) to decide support. Kernel message wording changes could affect accuracy. Several probes require privileges and may consume lockable memory, matching the public warning in `libbpf.h`.
- Study notes: this file shows libbpf’s philosophy for “support detection”: attempt a minimally valid kernel operation, then classify success or a known expected failure as support.
