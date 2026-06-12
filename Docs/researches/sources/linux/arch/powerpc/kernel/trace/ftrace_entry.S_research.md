# Research: sources/linux/arch/powerpc/kernel/trace/ftrace_entry.S

## Purpose
Implements the shared PowerPC ftrace assembly entry backend used for PPC32 and for PPC64 builds that use shared `ftrace.c`, including full pt_regs capture, direct-call handling, livepatch redirection, function-graph returns, and optional out-of-line tracing stubs.

## Important APIs/data structures
- Entry macros:
  `ftrace_regs_entry`, `ftrace_regs_exit`, `ftrace_regs_func`.
- Exported entry points:
  `ftrace_regs_caller`, `ftrace_caller`, `ftrace_stub`, optional `ftrace_stub_direct_tramp`.
- Patch points:
  `ftrace_call`, `ftrace_regs_call`.
- Livepatch support:
  `livepatch_handler`.
- Function graph support:
  `return_to_handler`.
- Reserved text:
  `ftrace_ool_stub_text`, `ftrace_tramp_text`, `ftrace_tramp_init`.

## Control flow
- On entry, the macros create a minimal frame for the traced function plus a switch-frame/pt_regs area, save GPRs and control state, determine traced IP and parent IP, load the correct ftrace callback or ops-specific function, and call it.
- Exit logic restores the possibly modified NIP/LR, TOC, and saved registers, then returns either via `bctr` or `blr` depending on out-of-line mode.
- Direct-call mode can bypass the generic tracing callback entirely and branch directly to a stored target.
- `livepatch_handler` handles the case where ftrace has rewritten a function entry to a livepatched replacement and needs a tiny custom return stack.
- `return_to_handler` is the graph tracer’s return bridge and packages a `ftrace_regs` view for `ftrace_return_to_handler()`.

## Dependencies
- Generic ftrace callback ABI, pt_regs layout, livepatch thread-info storage, PACA/TOC handling on PPC64, and optional out-of-line stub layout expected by `ftrace.c`.

## Integration points
- Core assembly glue for the `ftrace.c` backend.
- CALL_OPS, direct-call, livepatch, graph tracing, and out-of-line tracing all rely on specific saved fields and patch points in this file.

## Risks
- Extremely sensitive to compiler profiling sequence assumptions, pt_regs offsets, and out-of-line stub encoding.
- Livepatch path cannot allocate a normal stack frame and therefore uses a separate tiny stack discipline in thread info.
- Small mistakes here break tracing, return addresses, or unwinding globally.

## Test/build signals
- Build signals:
  many optional paths behind `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, `CONFIG_LIVEPATCH_64`, `CONFIG_FUNCTION_GRAPH_TRACER`, and `CONFIG_PPC_FTRACE_OUT_OF_LINE`.
- Useful validation:
  shared-backend function tracing on PPC32/PPC64, regs tracing, direct calls, livepatch with tracing enabled, and graph tracing.
