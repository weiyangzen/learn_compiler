# Research: sources/linux/arch/riscv/kernel/mcount.S

## Purpose
Implements the static `_mcount` and function-graph tracing assembly glue for RISC-V, plus fallback stubs when dynamic ftrace is absent or partially disabled.

## Important APIs/Data Structures
- `ftrace_stub`, `ftrace_stub_graph`, `return_to_handler`, and `_mcount`.
- Stack save/restore macros for normal tracing and return tracing.
- References `ftrace_trace_function`, `ftrace_graph_return`, `ftrace_graph_entry`, and `prepare_ftrace_return`.

## Control Flow
`ftrace_stub` and `ftrace_stub_graph` are no-op return targets. `return_to_handler` saves the return ABI, calls `ftrace_return_to_handler`, restores context, and jumps to the chosen continuation. When dynamic ftrace is disabled, `_mcount` checks whether graph tracing or normal tracing is active by comparing function pointers against stub targets. If graph tracing is enabled, it calls `prepare_ftrace_return`; if direct function tracing is enabled, it loads caller/caller-of-caller addresses and jumps through `ftrace_trace_function`.

## Dependencies
Depends on generic ftrace function pointers, assembly offsets, and the C-side graph tracing helper in `ftrace.c`.

## Integration Points
Provides the call target that compiler instrumentation emits and shares return-hook semantics with the higher-level ftrace backend.

## Risks
- Frame-pointer and calling-convention assumptions are architecture-specific and must stay aligned with compiler instrumentation.
- The static and dynamic-ftrace modes share symbol names in carefully controlled ways; config drift can break linkage.

## Test/Build Signals
- `_mcount` is explicitly exported.
- Config switches `CONFIG_DYNAMIC_FTRACE` and `CONFIG_FUNCTION_GRAPH_TRACER` change whether this file provides full tracing logic or just stubs.
