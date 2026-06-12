# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-helper2-addr-section-reuse.s

## Purpose
This file is the second small helper for the DWARF v5 address-section reuse input set. It represents `helper2.cpp`, defining `int foo2() { return 0; }` as `_Z4foo2v`, and contributes a separate compile unit with address-base metadata.

## Important APIs/Data Structures
The code symbol is `_Z4foo2v`. The debug model mirrors the first helper: a `DW_TAG_compile_unit`, a `DW_TAG_subprogram`, and a `DW_TAG_base_type` for `int`. The CU contains `DW_AT_producer`, language, source name, string-offset base, statement list, compilation directory, and `DW_AT_addr_base`.

## Control Flow
The function has no branches. It builds an `%rbp` frame, writes zero to `%eax`, tears down the frame, and returns. `.loc` entries map the prologue and return to `helper2.cpp`.

## Dependencies
The input uses x86-64 System V style assembly, ELF sections, CFI metadata, and DWARF v5 string-index and address-base forms. Like the first helper, it has no explicit `.debug_addr` section in this source.

## Integration Points
It integrates with the main address-section-reuse file and the first helper by adding another object-level CU and another function symbol. The repeated metadata shape helps stress whether the linker/BOLT pipeline can keep multiple similar helper CUs distinct.

## Risks
Because the file repeats the same hard-coded debug layout pattern with different strings and symbol names, accidental edits can make the two helper inputs indistinguishable. The CU address-base field is also fragile if a consumer expects a local address table contribution.

## Test/Build Signals
A successful assembly should expose `_Z4foo2v` and valid `.debug_info`, `.debug_abbrev`, `.debug_str_offsets`, `.debug_str`, and `.debug_line` sections. In the broader linked test, this input should not cause duplicate-string or address-base confusion with `helper1.cpp`.
