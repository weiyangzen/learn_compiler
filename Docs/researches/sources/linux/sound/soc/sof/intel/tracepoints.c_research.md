# Research: sources/linux/sound/soc/sof/intel/tracepoints.c

## Purpose
This file instantiates and exports Intel SOF tracepoints, specifically the HDA IRQ tracepoint.

## Important APIs/data structures
`CREATE_TRACE_POINTS` causes `<trace/events/sof_intel.h>` to emit tracepoint definitions rather than declarations. `EXPORT_TRACEPOINT_SYMBOL(sof_intel_hda_irq)` makes the HDA IRQ tracepoint available to other modules.

## Control flow
There is no runtime algorithm in this file. Its effect happens at compile and link time: tracepoint storage and metadata are generated once, and other Intel SOF code can call the tracepoint when HDA IRQs occur.

## Dependencies
The file depends on Linux tracepoint infrastructure and the event definitions in `trace/events/sof_intel.h`. Consumers depend on the exported symbol when built as separate modules.

## Integration points
It integrates Intel SOF HDA interrupt paths with ftrace/perf tracing. IRQ handling code can emit `sof_intel_hda_irq` without owning the tracepoint definition.

## Risks
Only one translation unit should define `CREATE_TRACE_POINTS` for this event header; duplicating it elsewhere would cause link conflicts. Removing the export would break modular users that reference the tracepoint.

## Test/build signals
Build success and module link success are the primary signals. Runtime validation is available by enabling the SOF Intel HDA IRQ trace event and observing records during audio DSP interrupts.
