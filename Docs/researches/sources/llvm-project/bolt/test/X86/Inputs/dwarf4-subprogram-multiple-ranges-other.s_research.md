# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-subprogram-multiple-ranges-other.s

## Purpose
This file is the companion translation-unit fixture for the multiple-range subprogram scenario. It uses `mainOther.cpp`, `_Z12doStuffOtheri`, and `_Z9mainOtheriPPKc` to provide a second set of fragmented functions and DWARF v4 range lists.

## Important APIs/Data Structures
The exported symbols are `_Z12doStuffOtheri` and `_Z9mainOtheriPPKc`. `_Z12doStuffOtheri` is split across a base text section and two unique basic-block sections. DWARF structures mirror the main fixture: a CU DIE with `DW_AT_ranges`, a ranged subprogram DIE for `doStuffOther`, a low/high-PC subprogram DIE for `mainOther`, formal parameters, base/pointer/const type DIEs, `.debug_ranges`, `.debug_str`, and `.debug_line`.

## Control Flow
`doStuffOther(int)` tests its argument, conditionally increments it in a unique section, then returns from another unique section. `mainOther` loads `argc`, calls `_Z12doStuffOtheri`, and returns the result. Debug control flow is encoded as a CU range list spanning both functions and a subprogram range list spanning only the split pieces of `doStuffOther`.

## Dependencies
The assembly depends on ELF unique section syntax, x86-64 System V calling conventions, CFI directives, and DWARF v4 `.debug_ranges` semantics. It also depends on stable local labels for range-list boundaries and line-table references.

## Integration Points
Together with the matching main fixture, this file lets BOLT tests exercise multiple CUs with similar fragmented subprogram shapes. It integrates with range-list rewriting, multi-CU symbol resolution, and debug-name/string preservation for C++ mangled names.

## Risks
Multi-file tests can mask mistakes if both CUs share similar names or offsets, so preserving per-CU range offsets is critical. A rewritten binary can fail subtly if ranges for `_Z12doStuffOtheri` are mixed with the similarly shaped `_Z7doStuffi` fixture. The artificial split sections also make section-order assumptions risky.

## Test/Build Signals
Expected signals are valid assembly, a `.debug_ranges` dump with separate range lists for the CU and `_Z12doStuffOtheri`, and BOLT output that preserves `doStuffOther`, `mainOther`, their formal parameters, and line references to `mainOther.cpp`.
