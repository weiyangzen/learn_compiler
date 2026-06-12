# Research: sources/linux/kernel/trace/trace_kprobe_selftest.h

## Purpose

This header declares the kprobe selftest target function shared between the standalone target compilation unit and the kprobe tracing selftest implementation.

## Important APIs and Data Structures

- `int kprobe_trace_selftest_target(int a1, int a2, int a3, int a4, int a5, int a6);` declares the probe target used by startup tests.
- The header defines no data structures, macros, or inline helpers.

## Control Flow

The header has no runtime control flow. It enables callers, especially `trace_kprobe.c`, to refer to the target implemented in `trace_kprobe_selftest.c`.

## Dependencies

There are no included dependencies. The declaration depends on the C translation units agreeing on the exact signature.

## Integration Points

The header is included by `trace_kprobe_selftest.c` for definition consistency and by `trace_kprobe.c` so selftest code can call and probe the target symbol.

## Risks

- A signature mismatch between declaration, implementation, and selftest call sites would cause build failures or invalid probe argument assumptions.
- Adding inline implementation here would risk defeating the selftest's need for a distinct probeable symbol.

## Test and Build Signals

Build signals are successful compilation of both the target file and `trace_kprobe.c`. Runtime signal remains the kprobe startup selftest successfully probing the declared function and validating its return value.
