# Research: sources/linux/tools/testing/selftests/bpf/progs/local_storage_bench.c
## Purpose
This file is a focused Linux BPF selftest source for local storage benchmark operations for task/socket/inode-style storage maps. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`.
- Key macros/constants: `HASHMAP_SZ 4194304`.
- Local/declared structs: `loop_ctx`, `task_struct`.
- BPF maps:
- `array_of_local_storage_maps (BPF_MAP_TYPE_ARRAY_OF_MAPS)`
- `array_of_hash_maps (BPF_MAP_TYPE_ARRAY_OF_MAPS)`
- Globals/data symbols: `important_hits`, `hits`, `get_local`, `_license`.
- BPF helper/kfunc calls observed: `bpf_map_lookup_elem`, `bpf_get_prandom_u32`, `bpf_task_storage_get`, `bpf_get_current_task_btf`, `bpf_loop`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `license`.
- Notable functions/programs:
- `do_lookup`
- `loop`
- `get_local [SEC("fentry/" SYS_PREFIX "sys_getpgid")]`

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
- Source length: 104 lines.
- SEC sections: `.maps`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
