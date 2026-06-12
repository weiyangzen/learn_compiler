# Research: sources/linux/tools/testing/selftests/bpf/test_loader.c

## Purpose
This file implements the generic BPF selftest loader used by test programs that encode expected verifier and runtime behavior in BTF declaration tags. It opens BPF objects from generated skeleton bytes, derives test cases from tags, loads programs in privileged and unprivileged modes, validates logs/disassembly/output streams, and optionally executes programs.

## Important APIs/Data Structures
`struct test_subspec` holds per-mode expectations: name, description, expected failure, expected log/xlated/JIT/stderr/stdout patterns, retval, execution flag, and capabilities. `struct test_spec` wraps privileged and unprivileged subspecs plus BTF path, log level, program flags, mode/arch/load masks, linear size, auxiliary status, and validity. Pattern matching uses `struct expected_msgs` and compiled POSIX regex when messages contain `{{...}}`.

## Control Flow
`test_loader__run_subtests()` calls `process_subtest()`. `process_subtest()` opens the object bytes, counts programs, parses each program's BTF decl tags through `parse_test_spec()`, and runs non-auxiliary programs in requested modes. `run_subtest()` handles arch/JIT gating, unprivileged capability dropping/restoring, object reopen, autoload selection for the target and auxiliary programs, verifier log setup, map autocreate filtering for unprivileged runs, object loading, verifier-log validation, optional xlated/JIT disassembly checks, optional struct_ops attachment, optional pre-execution callback, `bpf_prog_test_run_opts()`, stdout/stderr stream checks, and cleanup.

## Dependencies
It depends on libbpf, BTF APIs, test harness macros from `test_progs.h`, autoconf helpers, disassembly/JIT helpers, unprivileged sysctl helpers, and capability helpers. It uses POSIX regex, capabilities, generated skeleton byte providers, and BPF program stream read APIs.

## Integration Points
This loader is a central integration point for BPF verifier tests. BPF source files annotate functions with tags such as expected success/failure, expected messages, arch filters, flags, retval, and output expectations; this loader interprets those tags into kselftest subtests.

## Risks
The tag language is strict and order-sensitive for disassembly lines. Regex buffers are fixed-size. Capability transitions must be restored on every cleanup path. Some behavior is environment-sensitive: unprivileged BPF sysctl, JIT availability, architecture, efficient unaligned access, LLVM JIT disassembly support, and map types allowed without privileges.

## Test/Build Signals
Build success verifies all helper APIs and struct definitions. Runtime signals are kselftest subtest pass/fail/skip outcomes, verifier log mismatches, disassembly mismatches, unexpected load success/failure, and retval/output-stream mismatches.
