# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-cross-reference-different-abbrev-dst.s

## Purpose
This file is the destination side of a two-object DWARF v4 cross-CU reference fixture. It defines `main` from `inlinevar1.c` and exports debug-info symbols that another object can reference by address, deliberately using an abbrev set that differs from the source object.

## Important APIs/data structures
The code surface is a `main` function that materializes `42`, calls external `other`, adds the saved value, and returns. The debug surface exports global labels `debuginfo_func_inlined` and `debuginfo_var_var` on DIEs for an inline subprogram named `inlined` and a variable named `var`. `.debug_abbrev` defines compile-unit, subprogram, variable, and base-type abbreviations; `.debug_info` contains the referenced DIE labels; `.debug_str` provides the names.

## Control flow
`main` executes a short sequence: load `42`, push it, call `other`, pop, add, return. Debug-line state crosses `inlinevar1.c` and `inlinevar.h`, reflecting an inline header definition before the call to `other`.

## Dependencies
The assembly depends on the matching source-side object referencing the exported DIE labels. It also depends on a final link providing `other`, and on BOLT/LLVM preserving global debug labels in `.debug_info` well enough for `DW_FORM_ref_addr` relocations from the companion input.

## Integration points
The paired tests for forward and backward cross-CU references assemble this destination and the source in different orders, then validate that BOLT resolves references across CUs with different abbreviation layouts. This file supplies the target DIEs for `DW_AT_abstract_origin` references in the companion source fixture.

## Risks
The key risk is changing DIE placement around `debuginfo_func_inlined` or `debuginfo_var_var`, because external objects rely on those symbols resolving to specific DIE starts. Since the abbrev numbers are intentionally sparse (`1`, `3`, `4`, `5`), normalizing or regenerating the abbrev table could remove the "different abbrev" property.

## Test/build signals
A good build signal is clean assembly with `llvm-mc -dwarf-version=4 -filetype=obj -triple x86_64-unknown-linux`. A good debug signal is that the object exports relocatable references for the two debug symbols and that linked/BOLT-processed output keeps the destination DIEs usable by the source object's `DW_AT_abstract_origin` references.
