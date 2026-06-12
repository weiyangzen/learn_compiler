# Research: sources/linux/arch/sh/lib/mcount.S

## Purpose
- Implements the SH ftrace/mcount assembly entry machinery used for function tracing and graph tracing.

## Important APIs/Data Structures
- Important entry labels include _mcount, mcount, mcount_call, skip_trace, ftrace_graph_call, ftrace_caller, ftrace_call, ftrace_stub.
- Key assembler labels include _mcount, mcount, mcount_call, skip_trace, ftrace_graph_call, ftrace_caller.

## Control Flow
- Control flow is mostly straight-line assembly with early exits for alignment, short-length, or corner-case handling, then a final return through SH calling conventions.

## Dependencies
- Includes architecture and kernel interfaces: asm/ftrace.h, asm/thread_info.h, asm/asm-offsets.h.
- Depends on SH calling conventions, assembler macros such as `ENTRY`, and selection from `arch/sh/lib/Makefile` or related build rules.

## Integration Points
- Hooks directly into kernel tracing infrastructure through `_mcount`, `mcount`, `ftrace_caller`, and graph-tracing entry points.

## Risks
- This path is highly ABI-sensitive because it runs in every traced function prologue and interacts with tracing recursion, graph hooks, and optional stack-debug checks.

## Test/Build Signals
- File size is 287 lines, which is a rough signal of maintenance complexity and review surface.
- Build signals come from symbol selection in `arch/sh/lib/Makefile` and successful assembly/link of the expected entry labels.
