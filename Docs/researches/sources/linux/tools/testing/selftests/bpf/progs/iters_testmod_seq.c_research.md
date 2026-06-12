# Research: sources/linux/tools/testing/selftests/bpf/progs/iters_testmod_seq.c
## Purpose
This file is a focused Linux BPF selftest source for test-module custom sequence iterator kfunc contract. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`.
- Local/declared structs: `bpf_iter_testmod_seq`.
- Globals/data symbols: `res_empty`, `testmod_seq_empty`, `res_full`, `testmod_seq_full`, `res_truncated`, `testmod_seq_truncated`, `testmod_seq_getter_before_bad`, `testmod_seq_getter_after_bad`, `testmod_seq_getter_good`, `_license`.
- Kfunc/ksym externs:
- `int bpf_iter_testmod_seq_new(struct bpf_iter_testmod_seq *it, s64 value, int cnt) __ksym`
- `s64 *bpf_iter_testmod_seq_next(struct bpf_iter_testmod_seq *it) __ksym`
- `s64 bpf_iter_testmod_seq_value(int blah, struct bpf_iter_testmod_seq *it) __ksym`
- `void bpf_iter_testmod_seq_destroy(struct bpf_iter_testmod_seq *it) __ksym`
- `bpf_iter_testmod_seq_new(struct bpf_iter_testmod_seq *it, s64 value, int cnt) __ksym`
- `bpf_iter_testmod_seq_value(int blah, struct bpf_iter_testmod_seq *it) __ksym`
- `bpf_iter_testmod_seq_destroy(struct bpf_iter_testmod_seq *it) __ksym`
- BPF helper/kfunc calls observed: `bpf_iter_testmod_seq_new`, `bpf_iter_testmod_seq_next`, `bpf_iter_testmod_seq_value`, `bpf_iter_testmod_seq_destroy`, `bpf_for_each`.

## Control Flow
- Program entry is organized by SEC annotations: `raw_tp/sys_enter`, `?raw_tp`, `?socket`, `license`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- Notable functions/programs:
- `testmod_seq_empty [SEC("raw_tp/sys_enter")]`
- `testmod_seq_full [SEC("raw_tp/sys_enter")]`
- `testmod_seq_truncated [SEC("raw_tp/sys_enter")]`
- `testmod_seq_getter_before_bad [SEC("?raw_tp")]`
- `testmod_seq_getter_after_bad [SEC("?raw_tp")]`
- `testmod_seq_getter_good [SEC("?socket")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, selftest verifier annotation macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.
- Iterator objects must remain stack-backed, initialized before next/destroy, and destroyed exactly along all verifier-visible paths.

## Test/Build Signals
- Source length: 129 lines.
- SEC sections: `raw_tp/sys_enter`, `?raw_tp`, `?socket`, `license`.
- Annotation profile: mixed verifier fixture with 4 success annotation(s), 2 expected failure annotation(s), and 1 explicit retval check(s).
- Verifier/test attributes present: `__success`, `__failure`, `__retval`, `__log_level`.
- Verifier log fragments encoded in source:
- `fp-16=iter_testmod_seq(ref_id=1,state=active,depth=0)`
- `fp-16=iter_testmod_seq(ref_id=1,state=drained,depth=0)`
- `call bpf_iter_testmod_seq_destroy`
- `expected an initialized iter_testmod_seq as arg #1`
- GPL license section present: yes.
