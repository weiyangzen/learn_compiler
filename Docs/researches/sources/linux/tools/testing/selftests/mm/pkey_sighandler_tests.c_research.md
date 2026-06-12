# Research: sources/linux/tools/testing/selftests/mm/pkey_sighandler_tests.c

## Purpose
This test program exercises signal delivery and return when protection key 0, the default userspace key, is disabled. It verifies that SIGSEGV/SIGUSR handlers, alternate signal stacks, custom clone stacks, and pkey register restoration still behave correctly.

## Important APIs/data structures
Shared synchronization uses a global `pthread_mutex_t`, `pthread_cond_t`, and `siginfo_t siginfo`. Low-level helpers `syscall_raw()` and `clone_raw()` avoid glibc paths that may touch pkey-0-protected memory. `pkey_reg_restrictive_default()` builds a restrictive register value, while the test array `pkey_tests[]` lists five signal scenarios.

## Control flow
`main()` prints a kselftest header, skips if `is_pkeys_supported()` fails, then runs each function in `pkey_tests[]`. The SIGSEGV tests create threads or clone children with pkey-restricted stacks and wait for handlers to publish `siginfo`. The SIGUSR tests verify pkey register preservation across normal signal return and sigreturn from an alternate stack when pkey 0 is disabled.

## Dependencies
The file depends on `pkey-helpers.h`, `pkey_util.c` syscall wrappers, architecture pkey register helpers, POSIX signal APIs, pthreads, raw syscall numbers, and `kselftest.h`. It only implements raw syscall assembly for x86, i386, and arm64.

## Integration points
It is part of the mm pkey selftest family and complements `protection_keys.c` by stressing signal-frame and stack access behavior. The kernel interfaces under test include pkey register save/restore, signal delivery initialization state, `sigaltstack`, `clone`, `tkill`, and `sigreturn`.

## Risks
The test intentionally disables access to default-key memory, so accidental libc use on a restricted path can fault for reasons unrelated to the kernel behavior being checked. Raw clone and syscall ABI differences are architecture-sensitive. Detached threads exiting from signal handlers can make hangs possible if condition signaling fails.

## Test/build signals
Build success requires a supported architecture implementation of `syscall_raw()` and pkey helpers. Runtime pass signals are kselftest results for all five planned cases; unsupported pkeys skip. Failures show up as wrong `siginfo`, missing condition notification, unexpected SIGSEGV termination, or inability to restore pkey state after signal return.
