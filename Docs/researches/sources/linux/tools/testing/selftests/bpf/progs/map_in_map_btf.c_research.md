# Research: sources/linux/tools/testing/selftests/bpf/progs/map_in_map_btf.c
## Purpose
This file is a focused Linux BPF selftest source for map-in-map BTF value typing with list-head/spin-lock data. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- Local/declared structs: `node_data`, `bpf_list_node`, `map_value`, `bpf_list_head`, `bpf_spin_lock`, `inner_array_type`, `bpf_map`.
- BPF maps:
- `outer_array (BPF_MAP_TYPE_ARRAY_OF_MAPS)`
- Globals/data symbols: `_license`, `pid`, `done`, `add_to_list_in_inner_array`.
- BPF helper/kfunc calls observed: `bpf_get_current_pid_tgid`, `bpf_map_lookup_elem`, `bpf_obj_new`, `bpf_spin_lock`, `bpf_list_push_back`, `bpf_spin_unlock`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `license`.
- Notable functions/programs:
- `add_to_list_in_inner_array [SEC("fentry/" SYS_PREFIX "sys_nanosleep")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, experimental open-coded iterator or kptr helpers, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 73 lines.
- SEC sections: `.maps`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
