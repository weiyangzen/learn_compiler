# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-loclist.s

## Purpose
This file is a focused DWARF v5 location-list input for an optimized C++ function using a small aggregate. It represents `Foo1`, an always-inlined `helper(Foo1 &)`, and `foo(int)`.

## Important APIs/Data Structures
The runtime symbol is `_Z3fooi`. The main debug structure is `.debug_loclists` with one entry describing the local aggregate `foo` in pieces: one 4-byte piece from `%edi` and one 4-byte constant piece with literal `3`. The debug DIE tree includes an abstract inline helper, formal parameters, structure/member type information, a concrete `foo` subprogram, and an inlined-subroutine DIE.

## Control Flow
`foo` is optimized to compute `i + 3` with `leal 3(%rdi), %eax` and return. The source-level aggregate construction and inline helper call are represented only in debug metadata.

## Dependencies
The file depends on DWARF v5 `.debug_loclists`, `DW_AT_loclists_base`, `DW_FORM_loclistx`, `DW_FORM_addrx`, `.debug_addr`, and C++ name strings. The location expression uses `DW_OP_piece` and `DW_OP_stack_value`.

## Integration Points
BOLT integration focuses on preserving split aggregate variable locations when rewriting an optimized function. The file is useful for checking that loclist bases, piece expressions, and inlined-subroutine ranges remain coherent after layout changes.

## Risks
The variable location is semantically richer than a single register location; dropping either piece changes the reconstructed `Foo1` value. The inline-only helper has no runtime symbol, so consumers must rely on abstract-origin and inline DIE metadata.

## Test/Build Signals
The file should assemble with `_Z3fooi`, one `.debug_loclists` entry, and a `.debug_addr` table with the function start. A useful test signal is a DWARF dump showing the aggregate local as two 4-byte pieces across the function range.
