# Research: sources/linux/kernel/sched/smp.h

## Purpose
`smp.h` is a small private scheduler header for scheduler-to-core-kernel SMP callback boundaries. It exposes scheduler-specific callback declarations used around cross-CPU wakeup and call-function handling while hiding the `CONFIG_SMP` fallback for queue flushing.

## Important APIs/Data Structures
The file declares `sched_ttwu_pending(void *arg)`, the scheduler callback for pending try-to-wake-up work, and `call_function_single_prep_ipi(int cpu)`, a helper that prepares a single-CPU call-function IPI. Under `CONFIG_SMP`, it also declares `flush_smp_call_function_queue()`. In non-SMP builds, `flush_smp_call_function_queue()` is an empty inline.

The only included external type dependency is `<linux/types.h>`, which supplies `bool` and base kernel types needed by the declarations.

## Control Flow
Callers include this header to invoke scheduler-related SMP callbacks without open-coding `CONFIG_SMP` checks. In SMP builds, queue flushing is delegated to the real `flush_smp_call_function_queue()` implementation. In non-SMP builds, the flush call compiles away, preserving call-site buildability while expressing that there is no remote queue to drain.

## Dependencies
The declarations depend on implementations elsewhere in the scheduler/core kernel. The header itself depends only on basic Linux types and the preprocessor configuration symbol `CONFIG_SMP`.

## Integration Points
This header integrates scheduler wakeup work with generic SMP call-function/IPI infrastructure. It is the local include point for code that must prepare, receive, or flush scheduler-related cross-CPU callbacks without including larger scheduler internals.

## Risks
Because this header is a boundary between scheduler and SMP infrastructure, mismatched declarations or semantic drift in the non-SMP stub can break architecture-independent call sites. The no-op non-SMP flush is correct only if callers do not rely on side effects other than draining remote work. The callback signatures must remain consistent with the actual IPI and pending-wakeup implementations.

## Test/Build Signals
Build coverage should include both `CONFIG_SMP=y` and `CONFIG_SMP=n` so the extern declarations and inline stub are both compiled. Runtime signals in SMP builds are successful cross-CPU wakeups, absence of stuck pending wakeups, and no warnings around call-function queue flushing during scheduler or CPU hotplug activity.
