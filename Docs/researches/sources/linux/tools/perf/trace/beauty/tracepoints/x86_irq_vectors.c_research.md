# Research: sources/linux/tools/perf/trace/beauty/tracepoints/x86_irq_vectors.c

## Purpose
Maps x86 IRQ vector tracepoint numeric IDs to symbolic names for perf tracepoint display.

## Important APIs/Data Structures
Uses generated `x86_irq_vectors_array.c` and strarray formatting helpers for vector names.

## Control Flow
A tracepoint field value is treated as an array index; known vector numbers print names and unknown numbers fall back numerically.

## Dependencies
Depends on generated arrays from x86 tracepoint format/header sources and perf beauty helpers.

## Integration Points
Integrated into perf trace/tracepoint formatting for x86 interrupt vector events.

## Risks
This is x86-specific and depends on generated tables matching the running kernel's tracepoint definitions.

## Test/Build Signals
Build signal is generated array compilation. Runtime signal is symbolic vector names in x86 IRQ tracepoint output.
