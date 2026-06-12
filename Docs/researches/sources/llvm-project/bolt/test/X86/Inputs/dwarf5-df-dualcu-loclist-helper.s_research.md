# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-dualcu-loclist-helper.s

## Purpose
This optimized helper fixture is the location-list variant of the dual-CU test. It models the same `helper(int, int)`, `z`, and `d` source as the O0 helper, but compiled at O2 so parameter locations move through registers and `DW_OP_entry_value` expressions.

## Important APIs/Data Structures
The exported function is `_Z6helperii`; globals `z` and `d` are BSS objects. The key debug structure is `.debug_loclists.dwo`, with an offset table and a location list for `z_` that transitions from `%edi` to a `DW_OP_entry_value` stack value. Other structures include skeleton/DWO debug info, string offsets, `.debug_addr`, and line data.

## Control Flow
`_Z6helperii` copies `d_` to `%eax`, adds global `z` into `%edi`, adds global `d` into `%eax`, writes updated `z` and `d`, multiplies, and returns without a frame. The optimized code interleaves source lines and uses `#DEBUG_VALUE` comments to document variable-location changes.

## Dependencies
The fixture depends on optimized x86-64 code generation, DWARF v5 split-DWARF location lists, `DW_LLE_base_addressx`, `DW_LLE_offset_pair`, `DW_OP_entry_value`, and address-table indexes. It has no runtime calls.

## Integration Points
It pairs with `dwarf5-df-dualcu-loclist-main.s`, where `main` tail-calls `_Z6helperii`. The pair tests BOLT's ability to rewrite location-list ranges and address-indexed base addresses across multiple CUs with optimized code.

## Risks
Location-list ranges are tightly tied to `.Ltmp*` labels and function begin/end labels. Reordering or lengthening the function changes offsets that BOLT tests may check. The entry-value expression is specifically important; replacing it with a simpler location expression would reduce test coverage.

## Test/Build Signals
The source comment records `llc -O2` generation. Validation signals are a frame-less optimized helper, a `.debug_loclists.dwo` contribution with one offset entry, valid address-base references, and BOLT output that keeps parameter locations meaningful after rewriting.
