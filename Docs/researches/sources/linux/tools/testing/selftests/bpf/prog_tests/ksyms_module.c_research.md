# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/ksyms_module.c

## Purpose
Tests BPF ksym relocation against symbols provided by the BPF test module for both light skeleton and normal libbpf skeleton paths.

## Important APIs/Data Structures
Uses `test_ksyms_module.lskel.h`, `test_ksyms_module.skel.h`, `bpf_prog_test_run`, `bpf_prog_test_run_opts`, `bpf_program__fd`, and the module symbol `bpf_testmod_ksym` reported through skeleton BSS.

## Control Flow
The lskel subtest opens/loads the light skeleton, runs its program, and checks the module ksym value. The libbpf subtest opens/loads the normal skeleton, runs the same style of program, and checks the same BSS output.

## Dependencies
Depends on bpf_testmod being loaded and exporting `bpf_testmod_ksym`, generated skeletons, and test-run support.

## Integration Points
Integrates module ksym relocation with both generated skeleton modes and the BPF program test-run interface.

## Risks
Missing test module support causes failures unrelated to relocation logic. Normal and light skeleton paths can diverge, so both need independent validation.

## Test/Build Signals
Subtests are `lskel` and `libbpf`. Passing requires skeleton open/load, program test-run success, retval zero, and `out_bpf_testmod_ksym == 42`.
