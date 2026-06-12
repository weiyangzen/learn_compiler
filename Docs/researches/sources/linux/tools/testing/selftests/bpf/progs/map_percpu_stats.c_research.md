# Research: sources/linux/tools/testing/selftests/bpf/progs/map_percpu_stats.c
## Purpose
This file is a focused Linux BPF selftest source for map iterator reporting of per-CPU map element-count statistics. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Local/declared structs: `seq_file`, `bpf_map`.
- Globals/data symbols: `target_id`, `bpf_map_sum_elem_count`, `dump_bpf_map`, `_license`.
- Kfunc/ksym externs:
- `bpf_map_sum_elem_count(const struct bpf_map *map) __ksym`
- BPF helper/kfunc calls observed: `bpf_map_sum_elem_count`.

## Control Flow
- Program entry is organized by SEC annotations: `iter/bpf_map`, `license`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- Notable functions/programs:
- `bpf_map_sum_elem_count`
- `dump_bpf_map [SEC("iter/bpf_map")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Iterator objects must remain stack-backed, initialized before next/destroy, and destroyed exactly along all verifier-visible paths.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 24 lines.
- SEC sections: `iter/bpf_map`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
