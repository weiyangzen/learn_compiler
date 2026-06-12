# Research: sources/linux/tools/objtool/include/objtool/trace.h

## Purpose
Provides conditional tracing macros and declarations for debugging objtool's instruction-state and alternative-processing logic.

## Important APIs/Data Structures
- Global `trace` and `trace_depth` control trace output when `DISAS` is enabled.
- Macros `TRACE`, `TRACE_ADDR`, `TRACE_INSN`, `TRACE_INSN_STATE`, and `TRACE_ALT*` format trace events.
- Inline `trace_enable()`, `trace_disable()`, `trace_depth_inc()`, and `trace_depth_dec()` manage trace state.
- Functions `trace_insn_state()`, `trace_alt_begin()`, and `trace_alt_end()` implement detailed trace output.

## Control Flow
With `DISAS`, trace macros check `trace` and emit disassembly-aware messages. Alternative begin/end macros obtain an alternative name, call implementation helpers, and free the name. Without `DISAS`, all tracing compiles to no-ops.

## Dependencies
Depends on `objtool/check.h` and `objtool/disas.h`; active tracing relies on disassembly support.

## Integration Points
Used inside the checker to expose state transitions and alternative traversal without changing normal warning paths. It marks traced instructions via `insn->trace`.

## Risks
The non-`DISAS` macro signatures are slightly thinner than active signatures for some macros, so call sites must match existing forms. Trace output depends on disassembler availability and valid instruction metadata.

## Test/Build Signals
`DISAS` builds with tracing enabled should show instruction/state traces. Non-`DISAS` builds should compile the same checker paths without trace side effects.
