# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-split-dwarf4-monolithic-main.s

## Purpose
This is the main monolithic split-DWARF v5 input for a multi-function test. It embeds skeleton, `.dwo`, loclist, range-list, and address-table data in one assembly file while defining `use(int *, int *)` and `main`.

## Important APIs/Data Structures
Runtime symbols are `_Z3usePiS_` and `main`; debug strings also describe external or related `foo0`, `foo1`, and `foo2` functions. `.debug_loclists.dwo` contains entries for `argc`, `argv`, and a local value using `DW_OP_entry_value`. The skeleton uses `DW_AT_ranges` with `DW_FORM_rnglistx`, `.debug_rnglists` uses `DW_RLE_startx_length`, and `.debug_info.dwo` contains call-site DIEs with address-indexed return PCs.

## Control Flow
`use` mutates two pointed-to integers and returns. `main` contains optimized arithmetic and calls, with debug values tracking source variables across instruction labels; call-site metadata records return PCs for multiple calls.

## Dependencies
The file depends on split-DWARF v5 skeleton/DWO linkage, `.debug_addr`, `.debug_rnglists`, `.debug_loclists.dwo`, `.debug_str_offsets.dwo`, function-specific text sections, and DWARF call-site tags.

## Integration Points
It integrates with helper inputs that provide or model `foo0`, `foo1`, and `foo2`. BOLT must rewrite code ranges, address table entries, range-list entries, DWO loclists, and call-site return PCs as a coordinated unit.

## Risks
This input combines several fragile DWARF mechanisms: split units, range lists, loclists with base-address indices, entry values, and call-site return PCs. A tool can pass ordinary line-table checks while still corrupting DWO-only variable locations or skeleton range lists.

## Test/Build Signals
A successful assembly should expose `_Z3usePiS_`, `main`, a skeleton unit, a split compile unit, `.debug_rnglists`, `.debug_loclists.dwo`, `.debug_addr`, and call-site DIEs. Post-processing validation should confirm that skeleton ranges cover both text sections and that DWO loclists still resolve through the rewritten address table.
