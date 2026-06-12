# Research: sources/linux/kernel/sys.c

## Purpose
`sys.c` collects many core process, credential, resource-limit, namespace/UTS, `prctl`, usage accounting, and system-information syscalls. It is a central compatibility and policy boundary between userspace syscall arguments and kernel task, credential, signal, namespace, memory-management, and resource state.

## Important APIs/data structures
- Sysctls and exports: `overflowuid`, `overflowgid`, `fs_overflowuid`, `fs_overflowgid`, and `overflow_sysctl_table`.
- Priority APIs: `setpriority`, `getpriority`, `set_one_prio_perm()`, and `set_one_prio()`.
- Credential APIs: `__sys_setregid()`, `__sys_setgid()`, `__sys_setreuid()`, `__sys_setuid()`, `__sys_setresuid()`, `__sys_setresgid()`, `__sys_setfsuid()`, and `__sys_setfsgid()`.
- Process/session APIs: `getpid`, `gettid`, `getppid`, `setpgid`, `getpgid`, `getsid`, `ksys_setsid()`, and `setsid`.
- UTS APIs: `newuname`, `uname`, `olduname`, `sethostname`, `gethostname`, and `setdomainname`.
- Resource APIs: `do_prlimit()`, `prlimit64`, `setrlimit`, `getrlimit`, `old_getrlimit`, `getrusage`, and compat variants.
- `prctl` helpers cover memory-map mutation, speculation/shadow-stack architecture hooks, THP disable flags, subreapers, timerslack, names, PDEATHSIG, and other per-task controls.
- `getcpu` and `sysinfo` expose CPU/node and system memory/load information.

## Control flow
Most syscall wrappers validate userspace arguments, copy data in, acquire the relevant task/cred/signal/namespace lock, perform permission checks, update kernel state, and copy results back. Credential setters allocate and prepare new credentials, check namespace mappings and capabilities, update dumpability and keyrings where needed, then commit. `prlimit64` locates a task, checks ptrace-style permissions, clamps values, and updates signal resource limits under locking. `prctl` dispatches a large switch on option values to specialized helpers.

## Dependencies
The file depends on credentials, namespaces, pid lookup, scheduler priority, signal/session handling, UTS namespace locking, mm ownership, capabilities, rlimits, timerslack, resource accounting, compatibility structs, and architecture weak hooks for `prctl`.

## Integration points
Syscall tables bind userspace entries to `SYSCALL_DEFINE*` functions here. Sysctl initialization registers overflow ID tunables. Architecture code can override weak `arch_prctl_*` and shadow-stack/landing-pad hooks. Accounting and proc users consume `getrusage()` and related helpers.

## Risks
This file is security sensitive: wrong permission checks can allow unauthorized credential, priority, resource, UTS, or memory-map changes. User-copy length and compatibility conversions must remain exact. The local source includes a duplicated `prctl_get_tid_address()` declaration, which is a likely build issue if both copies are active in the same preprocessor configuration.

## Test/build signals
Signals include syscall ABI tests, LTP-style credential and rlimit tests, namespace tests, and compat syscall builds. Compile coverage depends on many config options including compatibility, MMU, UTS namespaces, and architecture `prctl` features. Runtime failures usually surface as syscall errno regressions or permission mismatches.
