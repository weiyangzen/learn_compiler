# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/SingleStepCheck.h

## Purpose
`SingleStepCheck.h` declares the public wrapper for the Linux arm64 single-step affinity workaround. It gives stepping code a platform-neutral way to request a scoped workaround without exposing fork/probe implementation details.

## Important APIs/data structures
On arm64/aarch64, `SingleStepWorkaround` stores a thread ID and original `cpu_set_t`, deletes copy operations, restores affinity in its destructor, and exposes `static std::unique_ptr<SingleStepWorkaround> Get(pid_t tid)`. On other platforms, the class only provides a stub `Get()` returning `nullptr`.

## Control flow
Callers invoke `Get(tid)` before a step operation. A non-null unique pointer means the thread has been prepared, and destruction restores the previous CPU affinity. A null result means no workaround is needed or preparation failed, so normal stepping proceeds.

## Dependencies
The header depends on `<sched.h>` for `cpu_set_t`, POSIX pid types, and `<memory>`. It is namespace-scoped to `lldb_private::process_linux`.

## Integration points
Linux native process/thread stepping can hold the returned object across a single-step operation. The stub implementation keeps call sites portable across non-arm64 Linux targets and avoids ifdef spread in higher-level code.

## Risks
The API does not report why `Get()` returned null; callers must treat it as best-effort. The arm64 implementation's correctness relies on destructor execution, so early process termination or ownership leaks would keep altered affinity longer than intended.

## Test/build signals
Build signals include both arm64 and non-arm64 compilation. Tests can verify the non-arm stub returns null and, on arm64-capable environments, that RAII restores affinity after a scoped object is destroyed.
