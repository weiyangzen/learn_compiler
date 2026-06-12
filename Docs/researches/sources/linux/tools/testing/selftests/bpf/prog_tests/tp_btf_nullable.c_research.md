# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tp_btf_nullable.c

## Purpose
This small wrapper runs BTF tracepoint nullable-argument tests when the BPF test module is available.

## Important APIs/data structures
The entry point is `test_tp_btf_nullable()`. It uses global `env.has_testmod` and `RUN_TESTS(test_tp_btf_nullable)` from the selftest framework with the generated `test_tp_btf_nullable.skel.h` skeleton.

## Control flow
The test checks `env.has_testmod`. If the kernel test module is absent, it skips. Otherwise it delegates all actual program tests to the skeleton through `RUN_TESTS`.

## Dependencies
Dependencies are `test_progs.h`, generated skeleton support, and a loaded/available BPF test module exporting the tracepoints and BTF needed by the BPF-side programs.

## Integration points
This file is a selftest runner bridge. The BPF-side skeleton contains the substantive nullable tracepoint coverage; userspace only gates it on test-module availability.

## Risks
A missing test module produces skip, not failure. Any detailed failure diagnosis requires inspecting the BPF-side skeleton source because this userspace file does not expose individual assertions.

## Test/build signals
Build requires the skeleton header. Runtime either skips without `env.has_testmod` or reports the `RUN_TESTS(test_tp_btf_nullable)` results.
