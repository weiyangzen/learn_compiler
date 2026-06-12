# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_global_funcs.c

## Purpose
This selftest exercises global BPF function support across many generated skeletons and specifically validates libbpf's legacy rewrite of `__arg_ctx` function arguments in BTF metadata.

## Important APIs/data structures
Most tests are invoked with `RUN_TESTS(test_global_func*)`. The custom `subtest_ctx_arg_rewrite()` uses `struct bpf_prog_info`, `struct bpf_func_info_min`, kernel/object BTF handles, and `struct btf_param`. Helper `check_ctx_arg_type()` asserts that rewritten parameters are pointers to `struct bpf_perf_event_data`.

## Control flow
`test_test_global_funcs()` runs seventeen global function skeleton suites, a deep-stack suite, and context-argument suite. If the `ctx_arg_rewrite` subtest runs, it first loads vmlinux BTF and skips when native kernel `bpf_subprog_arg_info` support is detected. Otherwise it opens the skeleton, enables the relevant program, loads it, fetches program func-info, loads the kernel-side object BTF by ID, walks subprogram records, and validates parameter types by function name.

## Dependencies
The file depends on many `test_global_func*.skel.h` headers, `test_global_func_ctx_args.skel.h`, libbpf internal BTF utilities, and `btf_helpers.h`.

## Integration points
It sits at the verifier/libbpf boundary: successful runs prove skeleton loading, verifier global subprogram support, BTF func-info emission, and compatibility rewriting.

## Risks
The ctx rewrite subtest is kernel-version sensitive and intentionally skips on newer native support. Function-name and BTF-layout assertions are brittle against BPF program changes.

## Test/build signals
Build requires all skeleton headers. Runtime success comes from `RUN_TESTS` suites plus matching BTF parameter checks for `subprog_ctx_tag` and `subprog_multi_ctx_tags`.
