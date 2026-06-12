# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/atomics.c

## Purpose

`atomics.c` validates BPF atomic operations on normal data/BSS memory using the light skeleton. It covers add, subtract, bitwise and/or/xor, compare-exchange, and exchange behavior.

## Important APIs and Data Structures

The file uses `atomics.lskel.h` and `struct atomics_lskel`. Each helper invokes a specific BPF program with `bpf_prog_test_run_opts()` and checks values in `skel->data` and `skel->bss`. The tested program fields include value/result pairs for 32-bit and 64-bit atomics, stack copies, and no-return atomic variants.

## Control flow

`test_atomics()` opens and loads the light skeleton, skips if the BPF object reports unsupported atomic-test prerequisites, and then dispatches named subtests for each operation. Each subtest runs one BPF program and asserts exact postconditions.

## Dependencies

The file depends on libbpf light skeleton support, `bpf_prog_test_run_opts()`, and `test_progs.h`. Compiler and JIT support for the atomic instructions under test is required unless the skeleton sets its skip flag.

## Integration points

This is the non-arena counterpart to arena atomic tests. It exercises verifier and runtime support for BPF atomic instructions against ordinary global and stack memory through the prog-test harness.

## Risks

Atomic result fields must match instruction semantics exactly, especially return-valued bitwise operations and compare-exchange failure/success cases. Unsupported feature detection must skip cleanly; otherwise older toolchains may report false failures.

## Test and Build Signals

Passing signals are successful light skeleton load, zero test-run errors, zero BPF retvals, and all expected data/BSS values matching. A skip after load indicates atomic tests are disabled or unsupported by the environment.
