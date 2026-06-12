# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/autoattach.c

## Purpose

`autoattach.c` tests libbpf skeleton auto-attach controls. It verifies that a program with autoattach disabled is not attached or triggered when the skeleton attach routine runs.

## Important APIs and Data Structures

The file uses `test_autoattach.skel.h`, `bpf_program__set_autoattach()`, `bpf_program__autoattach()`, and generated skeleton functions `test_autoattach__open_and_load()`, `test_autoattach__attach()`, and `test_autoattach__destroy()`. BSS booleans report whether each program was called.

## Control flow

`test_autoattach()` opens and loads the skeleton, disables autoattach on `prog2`, asserts the autoattach flags for both programs, attaches the skeleton, sleeps briefly to trigger attached behavior, and checks that only `prog1_called` is true.

## Dependencies

The file depends on libbpf skeleton autoattach APIs and `test_progs.h`. The generated BPF object defines the attach points and BSS flags.

## Integration points

This test protects the contract between skeleton-generated attach helpers and per-program autoattach settings. It is relevant for tests and applications that selectively attach only a subset of loaded programs.

## Risks

The test assumes the attached program is triggered by a short sleep or its attach point activity. If the BPF-side attach point changes, the C assertions must change with it. A false positive could occur if disabled program state is not initialized as expected.

## Test and Build Signals

Success is skeleton open/load, correct autoattach flag observations, successful skeleton attach, `prog1_called == true`, and `prog2_called == false`.
