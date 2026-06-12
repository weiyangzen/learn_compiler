# Research: sources/linux/arch/powerpc/platforms/powernv/opal-tracepoints.c

## Purpose
`opal-tracepoints.c` provides the runtime enable/disable plumbing and recursion guards for OPAL entry/exit tracepoints.

## Important APIs/Data Structures
- `opal_tracepoint_regfunc()` / `opal_tracepoint_unregfunc()`: tracepoint enable hooks.
- `struct static_key opal_tracepoint_key`: jump-label fastpath when `CONFIG_JUMP_LABEL` is enabled.
- `opal_tracepoint_refcount`: external fallback counter used when jump labels are unavailable.
- `DEFINE_PER_CPU(unsigned int, opal_trace_depth)`: recursion guard for tracing code that itself may invoke OPAL.

## Control Flow
- Register/unregister either increment/decrement the static key or a TOC-resident refcount.
- `__trace_opal_entry()` disables local IRQs, checks per-CPU depth, increments it, disables preemption, emits `trace_opal_entry()`, decrements depth, and restores IRQs.
- `__trace_opal_exit()` mirrors the same pattern and re-enables preemption after `trace_opal_exit()`.

## Dependencies
- Linux jump labels, percpu infrastructure, and tracepoint definitions from `asm/trace.h`.

## Integration Points
- Assembly OPAL wrappers can cheaply test whether tracing is enabled and call these hooks around firmware entry/exit.
- Trace consumers are standard ftrace/tracepoint users.

## Risks
- The entry/exit helpers manually manage IRQ and preemption state; mismatches would be severe.
- Recursion is suppressed rather than nested, so some inner OPAL calls are intentionally invisible.

## Test/Build Signals
- Build-time behavior changes with `CONFIG_JUMP_LABEL`.
- Runtime signal is correct trace emission without recursion storms when OPAL calls happen inside tracing paths.
