# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-helper1-addr-section-reuse.s

## Purpose
This assembly file is a small DWARF v5 BOLT test input for the address-section reuse scenario. It models `helper1.cpp`, defining `int foo() { return 0; }` as `_Z3foov`, with enough debug metadata to participate as a helper compilation unit in a linked test.

## Important APIs/Data Structures
The only code symbol is `_Z3foov`, a C++ function returning zero in `%eax`. The debug data is organized through `.debug_abbrev`, `.debug_info`, `.debug_str_offsets`, `.debug_str`, and `.debug_line`. The compile unit advertises `DW_AT_addr_base` with `DW_FORM_sec_offset`, while the subprogram DIE records `DW_AT_frame_base`, linkage name `_Z3foov`, source name `foo`, and a reference to the `int` base type.

## Control Flow
Runtime control flow is a single straight-line function: establish an `%rbp` frame, zero `%eax`, restore the frame, and return. Debug line labels bracket the prologue, return expression, and function end.

## Dependencies
The file depends on x86-64 assembler semantics, CFI directives, DWARF v5 forms, and string-offset tables. It does not define a `.debug_addr` contribution despite the compile unit carrying an address-base attribute.

## Integration Points
This helper is intended to be linked with the address-section-reuse main and sibling helper inputs. Its role is to supply another compile unit and symbol whose address-base metadata can exercise BOLT's handling of reused or synthesized `.debug_addr` state across inputs.

## Risks
The hard-coded `DW_AT_addr_base` value is sensitive to section layout. The absence of a local `.debug_addr` contribution is deliberate and could expose consumers that assume every CU with `DW_AT_addr_base` has an immediately matching address table.

## Test/Build Signals
The file should assemble as a standalone x86-64 object and preserve `_Z3foov`, `.debug_info`, `.debug_abbrev`, `.debug_str_offsets`, and `.debug_line`. A useful signal is that DWARF parsing does not reject the CU's address-base setup when linked with the related address-section-reuse inputs.
