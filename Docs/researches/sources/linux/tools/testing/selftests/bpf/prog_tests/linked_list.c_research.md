# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/linked_list.c

## Purpose
Exercises kernel support for BPF intrusive linked lists and related BTF validation. The file combines verifier-failure expectations, synthetic BTF load tests for `bpf_list_head`/`bpf_list_node` ownership rules, successful runtime list operations, and a separate `linked_list_peek` skeleton run.

## Important APIs/data structures
Uses `linked_list.skel.h`, `linked_list_fail.skel.h`, and `linked_list_peek.skel.h`. Important APIs include `bpf_prog_test_run_opts`, `bpf_object__find_program_by_name`, `bpf_program__set_autoload`, `bpf_map__update_elem`, and libbpf BTF construction calls such as `btf__add_struct`, `btf__add_field`, `btf__add_decl_tag`, and `btf__load_into_kernel`. `linked_list_fail_tests` maps individual failing program names to expected verifier log fragments. Synthetic BTF IDs model `bpf_spin_lock`, `bpf_list_head`, and `bpf_list_node`.

## Control flow
`test_linked_list()` iterates each expected-failure program, enabling one autoload target at a time and asserting load failure plus verifier text. It then calls `test_btf()` for manual BTF graph cases and runs `test_linked_list_success()` in multiple modes, toggling whether map/global fields are cleared after execution. Success tests run packet-style programs against `pkt_v4` and check zero retval. `test_linked_list_peek()` delegates all cases to `RUN_TESTS(linked_list_peek)`.

## Dependencies
Requires libbpf skeletons generated from the companion BPF objects, kernel verifier support for BPF linked-list kfuncs, BTF loading, `test_progs.h`, `test_btf.h`, and `network_helpers.h` packet fixtures.

## Integration points
This is a verifier and runtime regression suite for linked-list map/global/kptr storage. It integrates with the selftest subtest runner through `test__start_subtest` and with BTF kernel validation through direct `btf__load_into_kernel()` calls.

## Risks
The checks depend on exact verifier log substrings and error codes, so benign verifier wording changes can break the test. Synthetic BTF cases have precise byte offsets; layout or BTF policy changes need synchronized updates. The `leave_in_map` variants intentionally test cleanup/lifetime behavior and may expose reference leaks.

## Test/build signals
Passing signals include expected load failures for all fail programs, expected BTF error codes or success, zero retval from all list runtime programs, and successful `RUN_TESTS(linked_list_peek)` execution.
