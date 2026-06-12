# Research: sources/linux/tools/testing/selftests/bpf/test_verifier.c

## Purpose
`test_verifier.c` is the standalone legacy eBPF verifier selftest runner. It materializes verifier cases from `verifier/tests.h`, patches case-specific maps/programs/BTF/kfunc IDs into raw instructions, loads programs with expected verifier outcomes, optionally executes accepted programs, and validates verifier logs, translated instructions, and runtime return values.

## Important APIs/data structures
`struct bpf_test` is the central testcase descriptor: raw instructions, generated instruction helpers, expected and unexpected translated instruction subsequences, many `fixup_*` arrays for map/program/BTF patching, expected log strings, expected privileged/unprivileged results, flags, return data, program/attach type, kfunc name, func info, and BTF type data. Helper families include `bpf_fill_*()` dynamic program generators, map creators such as `create_map_spin_lock()`, `create_sk_storage_map()`, `create_map_timer()`, `create_map_kptr()`, kfunc patchers, `do_test_fixup()`, `do_test_single()`, and translated-insn matchers.

## Control flow
`main()` parses optional verbosity and numeric range arguments, determines unprivileged availability and JIT state, sets libbpf strict mode, initializes deterministic random state, and calls `do_test()`. `do_test()` loads `bpf_testmod.ko`, iterates selected testcases, runs eligible unprivileged mode first, then privileged mode, and prints a summary. `do_test_single()` skips unsupported prerequisites, performs all instruction fixups, loads optional BTF/func info, calls `bpf_prog_load()`, compares actual load result and verifier log against expectations, checks `insn_processed`, validates translated instructions, runs `bpf_prog_test_run_opts()` for accepted programs, closes all FDs, and updates pass/error counters.

## Dependencies
The runner depends on libbpf, kernel BPF/BTF APIs, `verifier/tests.h`, `test_btf.h`, `autoconf_helper.h`, `unpriv_helpers.h`, `cap_helpers.h`, `bpf_rand.h`, `bpf_util.h`, `testing_helpers.h`, `bpf_testmod.ko`, and kernel capabilities `CAP_NET_ADMIN`, `CAP_PERFMON`, and `CAP_BPF`.

## Integration points
Individual verifier case files under `verifier/` are included into `verifier/tests.h`, which is included here with `FILL_ARRAY`. The runner uses shared helpers for JIT probing, translated program retrieval, module load/unload, and unprivileged sysctl checks. Kfunc tests integrate with vmlinux and bpf_testmod BTF discovery.

## Risks
The runner mutates testcase instruction arrays during fixup and allocates large generated programs; incorrect cleanup or repeated runs of the same in-memory case can be risky. Expected verifier logs are string-fragment based and can fail on wording changes. Capability toggling and unprivileged sysctl/mitigation checks are environment-sensitive. Unsupported map/prog types are skipped, which can hide coverage gaps on older kernels.

## Test/build signals
Each case prints `#<idx>/u` and/or `#<idx>/p` with `OK`, `SKIP`, or verifier failure details. Final output is `Summary: <passed> PASSED, <skipped> SKIPPED, <failed> FAILED`; any errors produce failure exit. Build requires the generated testcase aggregate and libbpf/BTF headers.
