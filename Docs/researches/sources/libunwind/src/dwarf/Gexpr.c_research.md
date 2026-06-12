# Research: sources/libunwind/src/dwarf/Gexpr.c

## Purpose
Implements DWARF expression evaluation used to compute CFA expressions, register save locations, and value expressions during unwinding.

## Important APIs/Data Structures
Exports `dwarf_stack_aligned()` and `dwarf_eval_expr()`. Core internals include the operand-signature table, `read_operand()`, a fixed-size expression stack, and interaction with `struct dwarf_cursor`.

## Control Flow
`dwarf_eval_expr()` pushes an initial stack value, then reads opcodes and operands until the expression length is exhausted. It implements arithmetic, stack manipulation, dereference, register-relative addressing, CFA-relative evaluation, branching, and register-result reporting. `dwarf_stack_aligned()` is a specialized recognizer for a common CFA/RBP expression pattern.

## Dependencies
Depends on `dwarf_i.h`, `libunwind_i.h`, accessor callbacks for memory/register reads, and the DWARF opcode constants.

## Integration Points
Called from `Gparser.c` when evaluating `DW_CFA_expression`, `DW_CFA_val_expression`, and `DW_CFA_def_cfa_expression`. It is central to translating CFI programs into concrete cursor locations.

## Risks
Expression evaluation is security- and correctness-sensitive. The fixed stack depth, partial opcode coverage, and heavy reliance on remote memory reads make malformed or exotic DWARF expressions a major risk area.

## Test/Build Signals
Strong tests should cover arithmetic ops, branching, register results, CFA expressions, invalid stack behavior, and remote-address-space evaluation.
