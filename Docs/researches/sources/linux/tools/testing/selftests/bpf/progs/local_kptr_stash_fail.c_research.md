# Research: sources/linux/tools/testing/selftests/bpf/progs/local_kptr_stash_fail.c
## Purpose
This file is a focused Linux BPF selftest source for negative local kptr stash verifier behavior and ownership checks. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`, `"../bpf_experimental.h"`, `"bpf_misc.h"`.
- Local/declared structs: `node_data`, `bpf_rb_node`, `map_value`, `node_data2`.
- BPF maps:
- `some_nodes (BPF_MAP_TYPE_ARRAY)`
- Globals/data symbols: `stash_rb_nodes`, `drop_rb_node_off`, `_license`.
- BPF helper/kfunc calls observed: `bpf_map_lookup_elem`, `bpf_obj_new`, `bpf_kptr_xchg`, `bpf_obj_drop`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `tc`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `stash_rb_nodes [SEC("tc")]`
- `drop_rb_node_off [SEC("tc")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, experimental open-coded iterator or kptr helpers, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.
- Kptr ownership is sensitive to reference release, RCU/trusted-pointer state, and atomic exchange ordering.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 85 lines.
- SEC sections: `.maps`, `tc`, `license`.
- Annotation profile: negative verifier fixture with 2 expected failure annotation(s) and 0 explicit retval check(s).
- Verifier/test attributes present: `__failure`.
- Verifier log fragments encoded in source:
- `invalid kptr access, R2 type=ptr_node_data2 expected=ptr_node_data`
- `R1 must have zero offset when passed to release func`
- GPL license section present: yes.
