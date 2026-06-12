# Research: sources/linux/tools/testing/selftests/bpf/progs/iters_state_safety.c
## Purpose
This file is a focused Linux BPF selftest source for iterator lifetime state safety, initialization, draining, and destruction ordering. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<errno.h>`, `<string.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`.
- Key macros/constants: `ITER_HELPERS						\`.
- Local/declared structs: `bpf_iter_num`.
- Globals/data symbols: `_license`, `force_clang_to_emit_btf_for_externs`, `create_and_destroy`, `create_and_forget_to_destroy_fail`, `destroy_without_creating_fail`, `compromise_iter_w_direct_write_fail`, `compromise_iter_w_direct_write_and_skip_destroy_fail`, `compromise_iter_w_helper_write_fail`, `leak_iter_from_subprog_fail`, `valid_stack_reuse`, `double_create_fail`, `double_destroy_fail`, `next_without_new_fail`, `next_after_destroy_fail`, `__naked`, `zero`, `stacksafe_should_not_conflate_stack_spill_and_iter`.
- BPF helper/kfunc calls observed: `bpf_repeat`, `bpf_probe_read_kernel`, `bpf_iter_num_new`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `?raw_tp`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- Notable functions/programs:
- `force_clang_to_emit_btf_for_externs [SEC("?raw_tp")]`
- `create_and_destroy [SEC("?raw_tp")]`
- `create_and_forget_to_destroy_fail [SEC("?raw_tp")]`
- `destroy_without_creating_fail [SEC("?raw_tp")]`
- `compromise_iter_w_direct_write_fail [SEC("?raw_tp")]`
- `compromise_iter_w_direct_write_and_skip_destroy_fail [SEC("?raw_tp")]`
- `compromise_iter_w_helper_write_fail [SEC("?raw_tp")]`
- `subprog_with_iter`
- `leak_iter_from_subprog_fail [SEC("?raw_tp")]`
- `valid_stack_reuse [SEC("?raw_tp")]`
- `double_create_fail [SEC("?raw_tp")]`
- `double_destroy_fail [SEC("?raw_tp")]`
- `next_without_new_fail [SEC("?raw_tp")]`
- `next_after_destroy_fail [SEC("?raw_tp")]`
- `stacksafe_should_not_conflate_stack_spill_and_iter [SEC("?raw_tp"), SEC("?raw_tp")]`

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
- Source length: 426 lines.
- SEC sections: `license`, `?raw_tp`.
- Annotation profile: mixed verifier fixture with 3 success annotation(s), 12 expected failure annotation(s), and 0 explicit retval check(s).
- Verifier/test attributes present: `__success`, `__failure`, `__flag`, `__log_level`, `__naked`.
- Verifier log fragments encoded in source:
- `fp-8=iter_num(ref_id=1,state=active,depth=0)`
- `Unreleased reference id=1`
- `expected an initialized iter_num as arg #0`
- `returning from callee:`
- `expected uninitialized iter_num as arg #0`
- `invalid read from stack`
- `Unreleased reference`
- GPL license section present: yes.
