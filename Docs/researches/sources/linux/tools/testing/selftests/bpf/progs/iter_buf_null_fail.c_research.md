# Research: sources/linux/tools/testing/selftests/bpf/progs/iter_buf_null_fail.c
## Purpose
This file is a focused Linux BPF selftest source for iterator buffer nullability handling for bpf_map_elem iterators. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`.
- Globals/data symbols: `_license`, `iter_buf_null_deref`, `iter_buf_null_check_ok`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `iter/bpf_map_elem`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- Notable functions/programs:
- `iter_buf_null_deref [SEC("iter/bpf_map_elem")]`
- `iter_buf_null_check_ok [SEC("iter/bpf_map_elem")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.
- Iterator objects must remain stack-backed, initialized before next/destroy, and destroyed exactly along all verifier-visible paths.

## Test/Build Signals
- Source length: 39 lines.
- SEC sections: `license`, `iter/bpf_map_elem`.
- Annotation profile: mixed verifier fixture with 1 success annotation(s), 1 expected failure annotation(s), and 0 explicit retval check(s).
- Verifier/test attributes present: `__success`, `__failure`.
- Verifier log fragments encoded in source:
- `invalid mem access`
- GPL license section present: yes.
