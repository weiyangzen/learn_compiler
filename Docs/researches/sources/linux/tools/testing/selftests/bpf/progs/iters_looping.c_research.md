# Research: sources/linux/tools/testing/selftests/bpf/progs/iters_looping.c
## Purpose
This file is a focused Linux BPF selftest source for open-coded iterator loop-state convergence and verifier loop safety. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<errno.h>`, `<string.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`.
- Key macros/constants: `ITER_HELPERS						\`.
- Local/declared structs: `bpf_iter_num`.
- Globals/data symbols: `_license`, `force_clang_to_emit_btf_for_externs`, `consume_first_item_only`, `missing_null_check_fail`, `wrong_sized_read_fail`, `simplest_loop`.
- BPF helper/kfunc calls observed: `bpf_repeat`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `?raw_tp`, `socket`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `force_clang_to_emit_btf_for_externs [SEC("?raw_tp")]`
- `consume_first_item_only [SEC("?raw_tp")]`
- `missing_null_check_fail [SEC("?raw_tp")]`
- `wrong_sized_read_fail [SEC("?raw_tp")]`
- `simplest_loop [SEC("?raw_tp")]`
- `iterator_with_diff_stack_depth`
- `widening_stack_size_bug [SEC("socket")]`

## Dependencies
- Depends on libbpf helper/SEC macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.
- Iterator objects must remain stack-backed, initialized before next/destroy, and destroyed exactly along all verifier-visible paths.

## Test/Build Signals
- Source length: 216 lines.
- SEC sections: `license`, `?raw_tp`, `socket`.
- Annotation profile: mixed verifier fixture with 4 success annotation(s), 2 expected failure annotation(s), and 0 explicit retval check(s).
- Verifier/test attributes present: `__success`, `__failure`, `__flag`, `__log_level`, `__naked`.
- Verifier log fragments encoded in source:
- `R0 invalid mem access 'scalar'`
- `invalid access to memory, mem_size=4 off=0 size=8`
- `R0 min value is outside of the allowed memory range`
- GPL license section present: yes.
