# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bad_struct_ops.c

## Purpose

`bad_struct_ops.c` verifies libbpf/kernel diagnostics for invalid struct_ops skeletons. It checks that invalid program reuse and unused autoloaded struct_ops programs fail with expected log messages.

## Important APIs and Data Structures

The file uses `bad_struct_ops.skel.h`, `bad_struct_ops2.skel.h`, `start_libbpf_log_capture()`, `stop_libbpf_log_capture()`, `ASSERT_ERR()`, and `ASSERT_HAS_SUBSTR()`. `invalid_prog_reuse()` targets a duplicated function pointer use, while `unused_program()` targets an autoloaded program not referenced by maps.

## Control flow

`test_bad_struct_ops()` runs two subtests. Each opens the relevant skeleton, starts libbpf log capture, attempts to load, stops capture, asserts that load failed, and checks the log for a specific diagnostic substring before cleanup.

## Dependencies

The file depends on generated bad-struct-ops skeletons, libbpf log capture support, struct_ops verifier/libbpf behavior, and `test_progs.h`.

## Integration points

This test protects user-facing error reporting for struct_ops setup. It integrates generated skeleton loading with expected libbpf initialization diagnostics.

## Risks

The tests are string-sensitive: harmless diagnostic wording changes can fail assertions. They also depend on the intentionally invalid BPF objects remaining invalid for the same reasons.

## Test and Build Signals

Passing signals are skeleton open success, load failure, and captured logs containing the expected invalid-reuse or program-load messages. Missing skeletons or changed diagnostics are immediate build/runtime failures.
