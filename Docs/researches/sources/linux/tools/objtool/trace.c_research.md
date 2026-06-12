# Research: sources/linux/tools/objtool/trace.c

## Purpose
Implements detailed trace output for objtool CFI state transitions and alternative-instruction traversal when disassembly tracing is enabled.

## Important APIs/Data Structures
- Global `trace` and `trace_depth` back the macros in `trace.h`.
- `cfi_reg_name()` formats CFI register IDs, including special CFI pseudo-registers.
- `trace_cfi_reg*()` helpers print value/reference changes.
- `trace_insn_state()` compares previous and next `insn_state` values and prints changed CFI/register/attribute fields.
- `trace_alt_begin()` and `trace_alt_end()` annotate alternative traversal.

## Control Flow
State tracing skips unchanged states, prints the current instruction, iterates CFI registers, emits changed attributes, and marks the instruction as traced. Alternative tracing prints begin/end markers and, for jump-table alternatives, emits the synthetic jump or nop behavior with adjusted trace depth.

## Dependencies
Depends on `objtool/trace.h`, disassembly print helpers, CFI constants, architecture register names, and instruction type constants.

## Integration Points
Called by `TRACE_INSN_STATE`, `TRACE_ALT_BEGIN`, and `TRACE_ALT_END` macros from checker paths. It enhances debug diagnostics without affecting normal analysis decisions.

## Risks
`cfi_reg_name()` returns a static buffer for generated names, so callers duplicate names when needed. Trace formatting assumes symbols are available for alternative instructions.

## Test/Build Signals
When trace is enabled in a `DISAS` build, output should show CFI deltas and alternative markers. Instructions involved in trace get `insn->trace` set, which can influence diagnostic presentation.
