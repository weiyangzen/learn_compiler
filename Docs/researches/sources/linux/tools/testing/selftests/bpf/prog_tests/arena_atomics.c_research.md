# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/arena_atomics.c

## Purpose

`arena_atomics.c` validates atomic operations performed by BPF programs against arena memory. It checks arithmetic, bitwise, exchange, compare-exchange, use-after-free recovery, and acquire/release operations on arena-backed data.

## Important APIs and Data Structures

The file uses the generated `arena_atomics.skel.h` skeleton. Each helper obtains a program fd with `bpf_program__fd()`, runs it through `bpf_prog_test_run_opts()`, and asserts fields in `skel->arena`, `skel->data`, or both. Subtests cover `add`, `sub`, `and`, `or`, `xor`, `cmpxchg`, `xchg`, `uaf`, `load_acquire`, and `store_release`.

## Control flow

`test_arena_atomics()` opens the skeleton, skips all tests if the BPF program reports missing compiler/JIT support, loads the skeleton, and runs named subtests through `test__start_subtest()`. Each subtest directly invokes one BPF program and checks return values and arena side effects.

## Dependencies

The file depends on libbpf skeleton generation, `bpf_prog_test_run_opts()`, `test_progs.h`, and compiler/JIT support for arena atomics and `addr_space_cast`. Load-acquire/store-release subtests may skip independently based on skeleton data flags.

## Integration points

This prog test connects C-side assertions with BPF arena programs that mutate shared arena state. It is a regression test for verifier, JIT, compiler, and arena map behavior around atomic memory operations.

## Risks

Skip logic depends on BPF-side feature detection, so unsupported toolchains should skip rather than fail. Atomic semantics are sensitive to value width, address space, and JIT support; a bug can appear as either load failure, nonzero test-run retval, or wrong arena field values.

## Test and Build Signals

Build requires the generated skeleton and BPF object. Runtime success is all subtests passing or being explicitly skipped for unsupported acquire/release features. Key signals are exact expected values for 32-bit and 64-bit atomic results and zero UAF recovery failures.
