# Research: sources/linux/tools/testing/selftests/bpf/progs/linked_list.h
## Purpose
This file is a focused Linux BPF selftest source for shared data structures and declarations for linked-list selftests. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `"bpf_experimental.h"`.
- Key macros/constants: `LINKED_LIST_H`, `private(name) SEC(".bss." #name) __hidden __attribute__((aligned(8)))`.
- Local/declared structs: `bar`, `bpf_list_node`, `foo`, `bpf_list_head`, `bpf_spin_lock`, `map_value`, `array_map`.
- BPF maps:
- `map_of_maps (BPF_MAP_TYPE_ARRAY_OF_MAPS)`

## Control Flow
- Program entry is organized by SEC annotations: `.maps`.

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, experimental open-coded iterator or kptr helpers.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Included by companion BPF programs rather than loaded as an independent object.

## Risks
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 56 lines.
- SEC sections: `.maps`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- Verifier/test attributes present: `__hidden`.
- GPL license section present: no.
