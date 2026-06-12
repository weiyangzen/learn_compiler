# Research: sources/linux/arch/arc/include/asm/disasm.h

## Purpose
Declares the ARC architecture interface built around `flow`, `disasm_state`, `sign_extend`, `is_short_instr`, `__ARC_DISASM_H__`, and `IS_BIT`.

## Important APIs/Data Structures
- Data structures such as `struct flow` and `struct disasm_state`: describe hardware state or architecture-owned metadata layouts.
- Inline or declared helpers such as `sign_extend` and `is_short_instr`: entry points consumed by ARC low-level code.
- Macros/constants such as `__ARC_DISASM_H__`, `IS_BIT`, `BITS`, `MAJOR_OPCODE`, `MINOR_OPCODE`, and `FIELD_A`: compile-time contract exported by this header.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- This file is mostly self-contained within the architecture subtree and depends mainly on the standard Alpha/ARC low-level environment.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `struct flow`, `struct disasm_state`, `sign_extend`, `is_short_instr`, `__ARC_DISASM_H__`, and `IS_BIT`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
