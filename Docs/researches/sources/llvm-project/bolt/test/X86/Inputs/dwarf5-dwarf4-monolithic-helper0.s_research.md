# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-dwarf4-monolithic-helper0.s

## Purpose
This helper input contributes one DWARF v4 compile unit to a mixed-version monolithic-debug-info scenario. It defines `foo0(int)` and `fooVar0`, using classic DWARF v4 `.debug_loc` and absolute address forms so it can be paired with DWARF v5 inputs in the same linked binary.

## Important APIs/Data Structures
The text API is `_Z4foo0i`, a simple externally visible C++ function, and the data API is global `fooVar0` in `.bss`. Debug structures include `.debug_loc` for variable location ranges, `.debug_abbrev` entries for a v4 `DW_TAG_compile_unit`, global variable, abstract inline subprogram, concrete subprogram, formal parameter, local variable, and inlined subroutine. `.debug_info` uses `.short 4`, `DW_FORM_strp`, `DW_FORM_addr`, `DW_FORM_sec_offset`, and `DW_FORM_ref4`.

## Control Flow
`_Z4foo0i` receives its argument in `%edi`, computes `argc + 4` with `leal 4(%rdi), %eax`, and returns. The debug info represents both an abstract inlined helper-like `useFoo` shape and the concrete `foo0` body. The location list tracks a value first in `%edi` and later in `%eax`.

## Dependencies
The file depends on x86-64 ELF assembly, CFI directives, DWARF v4 consumers, and relocations against local function labels. It does not call other symbols. It is designed to link with the monolithic main and sibling helpers that define `foo1` and `foo2`.

## Integration Points
The key integration point is mixed DWARF rewriting: this v4 CU must coexist with DWARF v5 monolithic units without having its `.debug_loc`, `.debug_info`, or `.debug_abbrev` semantics accidentally upgraded or misinterpreted. `fooVar0` and `_Z4foo0i` are externally visible symbols expected by the linked test fixture.

## Risks
Risks include treating `.debug_loc` as v5 `.debug_loclists`, mishandling absolute `DW_FORM_addr` relocations after function movement, or losing the abstract/concrete subprogram relationship used by the inline metadata. Because this file uses `.file 1` while v5 siblings use `.file 0`, line-table index handling is also sensitive.

## Test/Build Signals
There are no embedded `RUN` or `CHECK` directives. A valid build signal is successful assembly as DWARF v4 and successful linkage with the monolithic test. Debug validation should show `_Z4foo0i`, `fooVar0`, `.debug_loc`, `.debug_info` version 4, and stable low/high PC ranges for the function.
