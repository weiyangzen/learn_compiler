# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-types-dwarf5-types-main.s

## Purpose
This main fixture is the `main`-side counterpart for type-signature tests that mix DWARF4 type content with DWARF5-adjacent handling. It encodes `Foo` and `Foo2` as separate type units and a normal CU that refers to them through signatures.

## Important APIs/Data Structures
The only executable symbol is `main`. The type data consists of two COMDAT `.debug_types` units with signatures `7448148824980338162` and `5322170643381124694`. The CU in `.debug_info` includes `main`, formal parameters, stack locals `f` and `f2`, pointer and base `char`/`int` types, and signature declaration DIEs for `Foo` and `Foo2`.

## Control Flow
The code loads `argv` elements based on `argc`, stores them into local stack slots that correspond to structure members, and returns zero. The debug records establish type units before the CU, then use `DW_AT_signature` references so local variable types can resolve through the type-unit table.

## Dependencies
The fixture depends on `.debug_types` COMDAT handling, DWARF v4 type-unit headers, `.debug_abbrev`, `.debug_info`, `.debug_str`, and `.debug_line`. It also depends on the surrounding test harness linking it with helper files that may use a different type-unit section style.

## Integration Points
BOLT must preserve cross-section type references and should not collapse or duplicate type units incorrectly when combining this input with helper-side type fixtures. It integrates with DIE offset rewriting, type signature lookup, and line information for `main.cpp`.

## Risks
The duplicated shape with `dwarf4-types-main.s` makes accidental edits hard to spot; the exact signatures and variable references matter. Rewriting `.debug_info` without retaining matching `.debug_types` contributions would leave local variables with unresolved types. COMDAT grouping also matters for link-time de-duplication.

## Test/Build Signals
Signals include successful assembly and a debug dump showing two type units plus a CU where `f` and `f2` resolve by signature. A BOLT regression should confirm both type signatures survive and that `main` source locations remain valid.
