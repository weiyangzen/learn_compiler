# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_verif_scale.c

## Purpose

This file is a verifier scalability test driver. It loads many large or loop-heavy BPF object files under specific program types and asserts whether each should pass or fail verifier validation.

## Important APIs/data structures

- `check_load()` opens a BPF object file, selects the first program, sets its program type, applies `testing_prog_flags()`, enables verifier log level `4 | extra_prog_load_log_flags`, and loads the object.
- `scale_test()` wraps `check_load()` with expected success/failure assertions and optional verifier stats logging.
- `libbpf_debug_print()` prints verifier log output when `env.verifier_stats` is enabled.
- Test entrypoints map object filenames to program types such as `SCHED_CLS`, `RAW_TRACEPOINT`, `CGROUP_SYSCTL`, `XDP`, `KPROBE`, `LWT_SEG6LOCAL`, and `CGROUP_SKB`.

## Control flow

Each exported test function is a small wrapper calling `scale_test()` with one object file, program type, and expected result. Most cases expect success. `test_verif_scale_loop3_fail()` explicitly expects verifier failure. `scale_test()` temporarily installs the debug print function when verifier statistics are requested, loads the object through `check_load()`, checks the returned error according to `should_fail`, and restores the previous print function.

## Dependencies

The file depends on `test_progs.h`, libbpf object loading, `extra_prog_load_log_flags`, `testing_prog_flags()`, and the listed `.bpf.o` files. It assumes each object has at least one program and can be type-overridden before load.

## Integration points

The exported functions are individually discovered by the selftest harness. This file is a central userspace driver for many verifier stress objects, including pyperf, strobemeta, bounded loops, helper-loop variants, sysctl, XDP, SEG6, and cgroup skb programs.

## Risks

Because these tests exercise verifier complexity limits, expected outcomes can change with verifier improvements or stricter checks. The debug print helper passes `va_list` to `vprintf()` in one branch and prints verifier logs only for matching formats, so logging behavior is tightly coupled to libbpf message formatting. Missing object files or wrong program types cause failures unrelated to verifier scalability.

## Test/build signals

Build success requires all referenced BPF object files. Runtime success means every wrapper's `scale_test()` observes the expected verifier result, with `loop3.bpf.o` failing and all other listed objects loading successfully under their assigned program types.
