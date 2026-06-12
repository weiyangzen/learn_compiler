# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/rbtree.c

## Purpose
This harness validates BPF rbtree helper and verifier behavior, including successful add/remove/search operations, BTF-type failures, generic verifier failures, and kptr search variants.

## Important APIs/data structures
- Success helpers run individual programs from `rbtree.skel.h` with `pkt_v4` via `bpf_prog_test_run_opts()`.
- Checks BSS/data fields such as `less_callback_ran`, `removed_key`, and `first_data`.
- `BTF_FAIL_TEST` and `RUN_BTF_FAIL_TEST` macros generate/dispatch expected BTF failure tests.
- Additional skeletons: `rbtree_fail`, `rbtree_btf_fail__wrong_node_type`, `rbtree_btf_fail__add_wrong_type`, `rbtree_search`, and `rbtree_search_kptr`.

## Control flow
Success subtests repeatedly open/load the success skeleton, run one BPF program, assert zero syscall/retval status, and validate BPF-side result fields. `test_rbtree_success()` dispatches these subtests. Separate entry points run BTF-failure skeletons, generic failure skeletons, and search/kptr skeletons through `RUN_TESTS`.

## Dependencies
Requires generated skeletons, packet fixture `pkt_v4`, BPF rbtree/kptr helper support, and verifier BTF checks.

## Integration points
The file acts as a user-space oracle for BPF rbtree data-structure semantics. It reads BPF-side state to verify callback execution, removal order, first-node behavior, and ownership/aliasing cases.

## Risks
Expected failure tests are tightly coupled to verifier diagnostics encoded in the skeletons. Success checks rely on exact BPF-side key values and callback counters.

## Test/build signals
Pass requires all success BPF programs to run with zero retval and expected state fields, and all `RUN_TESTS` groups to match their success/failure expectations.
