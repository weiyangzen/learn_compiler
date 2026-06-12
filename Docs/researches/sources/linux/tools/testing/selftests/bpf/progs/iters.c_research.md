# Research: sources/linux/tools/testing/selftests/bpf/progs/iters.c
## Purpose
This file is a focused Linux BPF selftest source for bpf_iter_num open-coded iterator verifier behavior across loops, state pruning, stack safety, and failure cases. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<stdbool.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`, `"bpf_compiler.h"`.
- Key macros/constants: `MY_PID_GUARD() if (my_pid != (bpf_get_current_pid_tgid() >> 32)) return 0`, `MY_PID_GUARD() ({ })`, `maybe_change_stack_slot(off) \`.
- Local/declared structs: `bpf_iter_num`.
- BPF maps:
- `amap (BPF_MAP_TYPE_HASH)`
- `hash_map (BPF_MAP_TYPE_HASH)`
- Globals/data symbols: `my_pid`, `arr`, `small_arr`, `iter_err_unsafe_c_loop`, `iter_err_unsafe_asm_loop`, `iter_while_loop`, `iter_while_loop_auto_cleanup`, `iter_for_loop`, `iter_bpf_for_each_macro`, `iter_bpf_for_macro`, `iter_pragma_unroll_loop`, `iter_manual_unroll_loop`, `iter_multiple_sequential_loops`, `iter_limit_cond_break_loop`, `iter_obfuscate_counter`, `iter_search_loop`, `iter_array_fill`, `iter_nested_iters`, `iter_nested_deeply_iters`, `iter_subprog_iters` and more.
- BPF helper/kfunc calls observed: `bpf_get_current_pid_tgid`, `bpf_iter_num_new`, `bpf_iter_num_next`, `bpf_iter_num_destroy`, `bpf_printk`, `bpf_for_each`, `bpf_for`, `bpf_repeat`, `bpf_map_lookup_elem`, `bpf_probe_read_kernel`, `bpf_get_prandom_u32`, `bpf_probe_read_user`, `bpf_get_current_comm`, `bpf_loop`.

## Control Flow
- Program entry is organized by SEC annotations: `.data.small_arr`, `.maps`, `?raw_tp`, `raw_tp`, `license`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- Notable functions/programs:
- `iter_err_unsafe_c_loop [SEC("?raw_tp")]`
- `iter_err_unsafe_asm_loop [SEC("?raw_tp")]`
- `iter_while_loop [SEC("raw_tp")]`
- `iter_while_loop_auto_cleanup [SEC("raw_tp")]`
- `iter_for_loop [SEC("raw_tp")]`
- `iter_bpf_for_each_macro [SEC("raw_tp")]`
- `iter_bpf_for_macro [SEC("raw_tp")]`
- `iter_pragma_unroll_loop [SEC("raw_tp")]`
- `iter_manual_unroll_loop [SEC("raw_tp")]`
- `iter_multiple_sequential_loops [SEC("raw_tp")]`
- `iter_limit_cond_break_loop [SEC("raw_tp")]`
- `iter_obfuscate_counter [SEC("raw_tp")]`
- `iter_search_loop [SEC("raw_tp")]`
- `iter_array_fill [SEC("raw_tp")]`
- `iter_nested_iters [SEC("raw_tp")]`
- `iter_nested_deeply_iters [SEC("raw_tp")]`
- `fill_inner_dimension`
- `sum_inner_dimension`
- `iter_subprog_iters [SEC("raw_tp")]`
- `iter_err_too_permissive1 [SEC("?raw_tp")]`
- `iter_err_too_permissive2 [SEC("?raw_tp")]`
- `iter_err_too_permissive3 [SEC("?raw_tp")]`
- `iter_tricky_but_fine [SEC("raw_tp")]`
- `iter_stack_array_loop [SEC("raw_tp")]`
- `fill`
- `sum`
- `iter_pass_iter_ptr_to_subprog [SEC("raw_tp")]`
- `delayed_read_mark [SEC("?raw_tp")]`
- `delayed_precision_mark [SEC("?raw_tp")]`
- `loop_state_deps1 [SEC("?raw_tp")]`
- Additional entries omitted from this compact report: 22.

## Dependencies
- Depends on libbpf helper/SEC macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.
- Iterator objects must remain stack-backed, initialized before next/destroy, and destroyed exactly along all verifier-visible paths.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 2069 lines.
- SEC sections: `.data.small_arr`, `.maps`, `?raw_tp`, `raw_tp`, `license`.
- Annotation profile: mixed verifier fixture with 25 success annotation(s), 17 expected failure annotation(s), and 0 explicit retval check(s).
- Verifier/test attributes present: `__success`, `__failure`, `__flag`, `__naked`.
- Verifier log fragments encoded in source:
- `math between map_value pointer and register with unbounded min value is not allowed`
- `unbounded memory access`
- `invalid mem access 'scalar'`
- `invalid mem access 'map_value_or_null'`
- `R1 type=scalar expected=fp`
- `math between fp pointer and register with unbounded`
- `arg#0 expected pointer to an iterator on stack`
- `misaligned stack access off -31+0 size 8`
- `math between fp pointer and register with unbounded min value is not allowed`
- GPL license section present: yes.
