# Research: sources/linux/arch/powerpc/kernel/trace/ftrace_64_pg_entry.S

## Purpose
Provides the PPC64 assembly entry stubs used by the `ftrace_64_pg.c` backend, including the main caller trampoline, graph caller, return-to-handler bridge, and reserved trampoline text areas.

## Important APIs/data structures
- `_GLOBAL_TOC(ftrace_caller)`: main tracing entry.
- `ftrace_call`: patch point for branching to the current ftrace callback.
- `ftrace_graph_call` / `ftrace_graph_caller`: graph tracing patch point and implementation.
- `_GLOBAL(return_to_handler)`: function-graph return bridge.
- `ftrace_tramp_text`, `ftrace_tramp_init`: reserved patchable trampoline spaces.
- `_mcount`: compatibility symbol that immediately returns to the saved caller.

## Control flow
- `ftrace_caller` checks `PACA_FTRACE_ENABLED`, saves a minimal frame and LR, computes the traced function IP and parent IP, calls through `ftrace_call`, optionally branches through the graph stub path, then restores LR/stack and returns.
- `ftrace_graph_caller` asks `prepare_ftrace_return()` for a possibly diverted return address and rewrites the caller’s saved LR slot before returning.
- `return_to_handler` saves return values and TOC, switches to kernel TOC if necessary, calls `ftrace_return_to_handler`, restores registers, then returns to the real saved return address.

## Dependencies
- PPC64 ABI/T0C conventions, PACA offsets, and graph tracing C helpers.
- Runtime patching from `ftrace_64_pg.c` which rewrites `ftrace_call` and `ftrace_graph_call`.

## Integration points
- Assembly half of the PPC64 page-granular ftrace backend.
- Exported `_mcount` symbol satisfies compiler profiling callsites even when dynamic ftrace later patches them.

## Risks
- Relies on exact stack-frame and LR-save assumptions from compiler-generated profiling sequences.
- Graph tracing rewrites caller stack frames directly, so ABI mismatches would corrupt returns.

## Test/build signals
- Build signals:
  function graph tracing adds additional paths and symbols.
- Useful validation:
  PPC64 function tracing, function-graph tracing, and module calls where TOC switching is required.
