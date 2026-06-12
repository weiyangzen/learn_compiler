# Research: sources/linux/tools/testing/selftests/bpf/progs/jeq_infer_not_null_fail.c
## Purpose
This file is a focused Linux BPF selftest source for negative verifier coverage for JEQ-based not-null inference on map-in-map metadata. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`.
- Local/declared structs: `bpf_map`.
- BPF maps:
- `m_hash (BPF_MAP_TYPE_HASH)`
- Globals/data symbols: `_license`, `jeq_infer_not_null_ptr_to_btfid`.
- BPF helper/kfunc calls observed: `bpf_map_lookup_elem`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `.maps`, `?raw_tp`.
- Notable functions/programs:
- `jeq_infer_not_null_ptr_to_btfid [SEC("?raw_tp")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 46 lines.
- SEC sections: `license`, `.maps`, `?raw_tp`.
- Annotation profile: negative verifier fixture with 1 expected failure annotation(s) and 0 explicit retval check(s).
- Verifier/test attributes present: `__failure`.
- Verifier log fragments encoded in source:
- `R8 invalid mem access 'map_value_or_null`
- GPL license section present: yes.
