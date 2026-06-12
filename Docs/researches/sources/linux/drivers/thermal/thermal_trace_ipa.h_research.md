# Research: sources/linux/drivers/thermal/thermal_trace_ipa.h

## Purpose
This trace header defines power allocator governor tracepoints for IPA-style thermal control, including requested power budgets, actor grants, and PID controller terms.

## Important APIs/Data Structures
Trace events are `thermal_power_allocator`, `thermal_power_actor`, and `thermal_power_allocator_pid`. Fields include thermal zone id, trip id, requested/sustainable/granted power, actor power requests, PID gains, error terms, and integral/cutoff values.

## Control Flow
The file contributes tracepoint definitions only. Power allocator code calls these events as it computes control output, allocates power to actors, and updates PID terms.

## Dependencies
It uses `TRACE_SYSTEM thermal_power_allocator`, Linux tracepoint macros, and `include/trace/define_trace.h`. It must be included exactly according to trace header conventions.

## Integration Points
The IPA/power allocator governor integrates with these tracepoints to expose controller internals without affecting control decisions when tracing is disabled.

## Risks
These fields are diagnostic ABI for thermal tuning workflows. Incorrect units or reordered meanings can mislead governor debugging. Tracepoints should not be used to enforce behavior because they may compile to very low overhead or be disabled at runtime.

## Test/Build Signals
Build signal is successful trace event generation. Runtime signal is available `thermal_power_allocator:*` events that show PID and actor allocation data during power allocator operation.
