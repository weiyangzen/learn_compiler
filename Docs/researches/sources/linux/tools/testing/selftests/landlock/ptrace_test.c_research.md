# Research: sources/linux/tools/testing/selftests/landlock/ptrace_test.c

## Purpose
Validates Landlock's ptrace scoping behavior across parent/child domain relationships and checks audit output for denied ptrace operations.

## Important APIs/Data Structures
Uses `landlock_create_ruleset`, `landlock_restrict_self`, `PTRACE_ATTACH`, `PTRACE_TRACEME`, `/proc/<pid>/environ` reads, Yama `ptrace_scope`, and audit helpers. The included `scoped_base_variants.h` supplies domain relationship variants.

## Control Flow
`create_domain()` installs a minimal Landlock domain. The `scoped_domains.trace` test computes whether parent and child may read or trace each other, accounting for Yama, then forks and coordinates with pipes while both sides test proc reads, `PTRACE_ATTACH`, and `PTRACE_TRACEME`. The audit fixture forces a denied parent-child trace path and matches expected Landlock audit records.

## Dependencies
Depends on Landlock and ptrace syscalls, `common.h` capability helpers, `audit.h`, and `/proc/sys/kernel/yama/ptrace_scope` when present.

## Integration Points
Reuses common scoped-domain variants shared with signal and abstract UNIX socket tests. Audit checks integrate Landlock denial records with kselftest expectations.

## Risks
Yama policy can narrow the tested matrix, causing incomplete coverage rather than pure Landlock-only behavior. Ptrace and procfs access are capability-sensitive, so capability dropping is central to correctness.

## Test/Build Signals
Builds as a kselftest C harness test. Passing signals include expected `EACCES` for proc reads, `EPERM` for denied ptrace, clean child exit status, and matching audit counters.
