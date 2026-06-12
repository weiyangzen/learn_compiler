# Research: sources/linux/tools/testing/selftests/bpf/progs/iters_num.c
## Purpose
This file is a focused Linux BPF selftest source for numeric iterator boundary, count, and accumulation behavior. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<limits.h>`, `<linux/errno.h>`, `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`.
- Local/declared structs: `bpf_iter_num`.
- Globals/data symbols: `res_empty_zero`, `num_empty_zero`, `res_empty_int_min`, `num_empty_int_min`, `res_empty_int_max`, `num_empty_int_max`, `res_empty_minus_one`, `num_empty_minus_one`, `res_simple_sum`, `num_simple_sum`, `res_neg_sum`, `num_neg_sum`, `res_very_neg_sum`, `num_very_neg_sum`, `res_very_big_sum`, `num_very_big_sum`, `res_neg_pos_sum`, `num_neg_pos_sum`, `res_invalid_range`, `num_invalid_range` and more.
- BPF helper/kfunc calls observed: `bpf_for`, `bpf_iter_num_new`, `bpf_iter_num_destroy`, `bpf_iter_num_next`.

## Control Flow
- Program entry is organized by SEC annotations: `raw_tp/sys_enter`, `license`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- Notable functions/programs:
- `num_empty_zero [SEC("raw_tp/sys_enter")]`
- `num_empty_int_min [SEC("raw_tp/sys_enter")]`
- `num_empty_int_max [SEC("raw_tp/sys_enter")]`
- `num_empty_minus_one [SEC("raw_tp/sys_enter")]`
- `num_simple_sum [SEC("raw_tp/sys_enter")]`
- `num_neg_sum [SEC("raw_tp/sys_enter")]`
- `num_very_neg_sum [SEC("raw_tp/sys_enter")]`
- `num_very_big_sum [SEC("raw_tp/sys_enter")]`
- `num_neg_pos_sum [SEC("raw_tp/sys_enter")]`
- `num_invalid_range [SEC("raw_tp/sys_enter")]`
- `num_max_range [SEC("raw_tp/sys_enter")]`
- `num_e2big_range [SEC("raw_tp/sys_enter")]`
- `num_succ_elem_cnt [SEC("raw_tp/sys_enter")]`
- `num_overfetched_elem_cnt [SEC("raw_tp/sys_enter")]`
- `num_fail_elem_cnt [SEC("raw_tp/sys_enter")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Iterator objects must remain stack-backed, initialized before next/destroy, and destroyed exactly along all verifier-visible paths.

## Test/Build Signals
- Source length: 242 lines.
- SEC sections: `raw_tp/sys_enter`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
