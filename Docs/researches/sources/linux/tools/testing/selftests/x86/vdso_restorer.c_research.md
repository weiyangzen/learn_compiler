# Research: sources/linux/tools/testing/selftests/x86/vdso_restorer.c

## Purpose
Checks that signal handlers use the vDSO restorer path and that signal action flags/prototypes are handled correctly.

## Important APIs/Data Structures
Defines `struct real_sigaction`, handlers `handler_with_siginfo()` and `handler_without_siginfo()`, and `main()` using raw `rt_sigaction` knowledge and `dlfcn` lookup.

## Control Flow
`main()` locates/restores signal action details, installs handlers with and without `SA_SIGINFO`, triggers signals, and verifies that the restorer field or behavior matches the vDSO signal trampoline expectations.

## Dependencies
Uses POSIX signals, raw syscall signal action layout, dynamic symbol lookup, and vDSO restorer conventions.

## Integration Points
Tests the ABI between libc signal setup, kernel signal frame creation, and vDSO-provided restorer code.

## Risks
Libc may wrap or hide restorer fields differently; architecture-specific struct layouts must match the kernel ABI.

## Test/Build Signals
Success requires both handler styles to run and restorer checks to match expected vDSO behavior.
