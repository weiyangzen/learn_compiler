# Research: sources/linux/arch/sparc/lib/mcount.S

## Purpose
Out-of-line profiling and ftrace entry logic for SPARC, covering classic `-pg` profiling, function tracing, dynamic ftrace, and graph tracing.

## Important APIs/Data Structures
- Main symbols: `mcount`, `_mcount`, `ftrace_stub`, and, depending on build config, `ftrace_caller`, `ftrace_call`, `ftrace_graph_call`, `ftrace_graph_caller`, and `return_to_handler`.
- Important external integration points are the global tracer function pointers and helper callbacks like `prepare_ftrace_return`.

## Control Flow
The core `mcount` entry is mostly build-time dispatch. With tracing disabled it returns immediately. With classic function tracing it compares the active tracer callback against the stub and optionally saves a register window before jumping into the tracing function. With graph tracing enabled it also sets up the return-hook path that eventually feeds `prepare_ftrace_return` and `ftrace_return_to_handler`.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`; the effective control flow is heavily gated by `CONFIG_FUNCTION_TRACER`, `CONFIG_DYNAMIC_FTRACE`, and `CONFIG_FUNCTION_GRAPH_TRACER`. Build-visible context: `lib-$(CONFIG_SPARC64) += mcount.o ipcsum.o hweight.o ffs.o`

## Integration Points
This is the architecture glue that makes compiler-inserted profiling calls and the generic ftrace framework work on SPARC.

## Risks
Tracing entry code runs in every instrumented function, so even a small calling-convention mistake is catastrophic. The build-time ifdef matrix is the main maintenance risk.

## Test/Build Signals
The source is 126 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are register window saves. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
