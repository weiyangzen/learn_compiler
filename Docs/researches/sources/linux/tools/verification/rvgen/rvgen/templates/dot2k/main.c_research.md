# Research: sources/linux/tools/verification/rvgen/rvgen/templates/dot2k/main.c

## Purpose
Template for generated DOT automaton runtime-verification monitors in the kernel.

## Important APIs/data structures
Defines monitor metadata, tracepoint handler placeholders, attach/detach placeholders, and module init/exit registration hooks.

Observed top-level signals: `#define MODULE_NAME "%%MODEL_NAME%%"`, `#define RV_MON_TYPE RV_MON_%%MONITOR_TYPE%%`.

## Control flow
Module init registers the monitor and attaches trace probes; failures unwind registration. Exit detaches probes and unregisters the monitor.

## Dependencies
Uses ftrace/tracepoint/module/runtime-verification headers plus `rv/instrumentation.h`, `rv_trace.h`, and generated trace/model headers.

## Integration points
Filled by the dot2k generator for monitors based on explicit automata graphs.

## Risks
Incorrect attach/detach placeholder content can leave probes registered or fail module load. Generated handlers must match tracepoint prototypes.

## Test/build signals
Kernel build should compile the generated monitor, and module init should attach all requested tracepoints without error.
