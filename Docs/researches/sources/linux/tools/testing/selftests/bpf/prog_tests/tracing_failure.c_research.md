# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tracing_failure.c

## Purpose
This file validates expected failure modes for tracing programs: prohibited spin-lock helper use at attach time, denying tracing on restricted kernel functions, and rejecting fexit-style attachment to `__noreturn` functions.

## Important APIs/data structures
Entry point `test_tracing_failure()` dispatches subtests. `test_bpf_spin_lock()` selectively autoloads `test_spin_lock` or `test_spin_unlock`. `test_tracing_fail_prog()` autoloads a named program, installs a verifier log buffer with `bpf_program__set_log_buf()`, and checks for an expected diagnostic substring. `test_tracing_deny()` uses `libbpf_find_vmlinux_btf_id()`.

## Control flow
Spin-lock subtests open the skeleton, enable one program, load successfully, then expect attach to fail. Other subtests open the skeleton, find and autoload a named program, load it expecting failure, and assert the verifier/log output contains the expected rejection message. The `tracing_deny` subtest skips if `__rcu_read_lock` BTF ID is unavailable.

## Dependencies
Dependencies include generated `tracing_failure.skel.h`, vmlinux BTF, tracing attach policy in the kernel, and precise verifier/log messages.

## Integration points
The file integrates selftest assertion logic with libbpf program autoload controls and verifier log capture. It verifies kernel policy as exposed through load/attach APIs.

## Risks
Expected log message text is brittle across kernel wording changes. Availability of `__rcu_read_lock` depends on kernel config such as `CONFIG_PREEMPT_RCU`. The spin-lock tests expect load success followed by attach failure, so moving validation earlier in the kernel would change the observed signal.

## Test/build signals
Passing signals are expected attach failure for spin lock/unlock programs, expected load failures with matching substrings for denied tracing and fexit-noreturn cases, and skip when the required BTF target is absent.
