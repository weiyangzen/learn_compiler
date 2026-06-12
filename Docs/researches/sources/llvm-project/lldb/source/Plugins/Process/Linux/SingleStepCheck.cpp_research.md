# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/SingleStepCheck.cpp

## Purpose
`SingleStepCheck.cpp` implements an arm64/aarch64 Linux workaround for old kernels where single-stepping and watchpoints fail on non-boot CPUs after suspend. If the runtime probe finds broken CPUs, LLDB temporarily pins stepped threads to CPU 0.

## Important APIs/data structures
The active implementation exists only under `__arm64__` or `__aarch64__`. `SingleStepWorkaround::Get(pid_t)` probes once via a static `workaround_needed`, captures the target thread's original `cpu_set_t`, pins it to CPU 0, and returns an RAII object. The destructor restores the original affinity. Helper types/functions include `Child()`, `ChildDeleter`, and `WorkaroundNeeded()`.

## Control flow
`WorkaroundNeeded()` forks a traceable child that repeatedly `SIGSTOP`s itself and then spins. The parent reads available CPUs, waits for the child stop, iterates each CPU, sets child affinity to that CPU, issues `PTRACE_SINGLESTEP`, waits for SIGTRAP, and treats the first failure as evidence of the kernel bug. If CPU 0 itself is broken, the workaround is not attempted. `Get()` applies the workaround only when this probe says it is needed.

## Dependencies
The implementation depends on `ptrace`, `fork`, `waitpid`, `sched_getaffinity`, `sched_setaffinity`, POSIX signals, `NativeProcessLinux::PtraceWrapper`, LLDB `Status`, LLVM `RetryAfterSignal`, and POSIX logging categories.

## Integration points
Linux thread stepping code can request a `SingleStepWorkaround` around a step operation. The RAII lifetime lets normal control flow restore affinity after stepping, while logging through `POSIXLog::Thread` exposes failures to diagnostics.

## Risks
The probe forks and ptraces a child, so locked-down environments may deny it and silently disable the workaround. CPU hotplug after the static probe is not re-evaluated. Affinity restoration can fail if the thread exits or permissions change. Pinning to CPU 0 may be impossible in constrained cpusets.

## Test/build signals
This code is compiled only on arm64/aarch64. Functional signals require simulated or real ptrace/affinity behavior, including failure paths for fork, affinity changes, single-step failure, and restore failure. Non-arm builds should compile the stub from the header instead.
