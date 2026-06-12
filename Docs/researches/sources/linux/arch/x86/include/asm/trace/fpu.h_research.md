# Research: sources/linux/arch/x86/include/asm/trace/fpu.h

## Purpose
Declares x86 FPU tracepoints used to observe save/restore and activation state transitions around task FPU handling. The file is instrumentation-only and does not implement FPU logic itself.

## Important APIs/Data Structures
The central template is `DECLARE_EVENT_CLASS(x86_fpu, TP_PROTO(struct fpu *fpu), ...)`, which records the `struct fpu *`, `TIF_NEED_FPU_LOAD`, and XSAVE header fields `xfeatures` and `xcomp_bv`. It instantiates `x86_fpu_before_save`, `x86_fpu_after_save`, `x86_fpu_regs_activated`, `x86_fpu_regs_deactivated`, `x86_fpu_dropped`, `x86_fpu_copy_dst`, and `x86_fpu_xstate_check_failed`.

## Control Flow
Call sites in the FPU subsystem fire one of the concrete trace events with a `struct fpu *`. The tracepoint fast-assign path snapshots thread-load state and, if `X86_FEATURE_OSXSAVE` is present, pulls XSAVE metadata from `fpu->fpstate->regs.xsave.header` for the trace record.

## Dependencies
It depends on `linux/tracepoint.h` plus x86 FPU state definitions that supply `struct fpu`, `test_thread_flag()`, `boot_cpu_has()`, and `X86_FEATURE_OSXSAVE`. The include trailer with `trace/define_trace.h` expects normal Linux tracepoint generation semantics.

## Integration Points
This header is included by tracepoint users in x86 FPU save/restore paths and by the trace build machinery which materializes the tracepoints. Tools such as ftrace or perf can subscribe to these events to correlate task FPU transitions with faults or performance anomalies.

## Risks
The tracepoint reads deep into `fpu->fpstate` without local null checks, so it assumes callers only instrument fully initialized FPU state. Because the event payload changes with CPU feature availability, analysts must interpret zeroed XSAVE fields carefully on systems without OSXSAVE.

## Test/Build Signals
A successful build requires the tracepoint macros and FPU structures to match. Runtime signal comes from the presence of the named `x86_fpu:*` events and whether they show coherent `load_fpu`, `xfeatures`, and `xcomp_bv` values during FPU-heavy workloads.
