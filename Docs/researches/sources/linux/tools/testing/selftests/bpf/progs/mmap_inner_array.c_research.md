# Research: sources/linux/tools/testing/selftests/bpf/progs/mmap_inner_array.c
## Purpose
This file is a focused Linux BPF selftest source for mmap-able inner array map behavior inside map-in-map containers. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`.
- Local/declared structs: `inner_array_type`, `bpf_map`.
- BPF maps:
- `outer_map (BPF_MAP_TYPE_HASH_OF_MAPS)`
- Globals/data symbols: `_license`, `pid`, `match_value`, `done`, `pid_match`, `outer_map_match`, `add_to_list_in_inner_array`.
- BPF helper/kfunc calls observed: `bpf_get_current_pid_tgid`, `bpf_map_lookup_elem`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `.maps`.
- Notable functions/programs:
- `add_to_list_in_inner_array [SEC("fentry/" SYS_PREFIX "sys_nanosleep")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 57 lines.
- SEC sections: `license`, `.maps`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
