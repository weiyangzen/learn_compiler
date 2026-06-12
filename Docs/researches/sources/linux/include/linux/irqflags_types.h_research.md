# Research: sources/linux/include/linux/irqflags_types.h

## Purpose
This header defines the trace event payload structure used for IRQ tracing state.

## Important APIs and Data Structures
`struct irqtrace_events` contains `unsigned int irqentry` and `int hardirq` fields. There are no functions or macros beyond the include guard.

## Control Flow
The structure is populated by code that records IRQ trace events; this header only supplies the shared type.

## Dependencies
It has no external includes and only relies on basic C scalar types.

## Integration Points
It integrates with IRQ flags tracing and lockdep-related code through `linux/irqflags.h`.

## Risks
Changing field names or types would affect trace data producers and consumers. Because the structure is small, implicit padding/layout assumptions should be considered before modification.

## Test/Build Signals
Build coverage should include `CONFIG_TRACE_IRQFLAGS`. Runtime validation is indirect through IRQ trace event recording and lockdep state reporting.
