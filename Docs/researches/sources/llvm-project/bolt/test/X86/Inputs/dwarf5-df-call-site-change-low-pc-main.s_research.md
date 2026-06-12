# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-call-site-change-low-pc-main.s

## Purpose
This split-DWARF main fixture tests call-site handling when BOLT changes low-PC values. It defines `use(int *, int *)`, globals `x` and `y`, and `main`, which tail-calls external `helper(x, y)` after updating the globals.

## Important APIs/data structures
The exported symbols are `_Z3usePiS_`, `main`, `x`, and `y`; `_Z6helperii` is external. Debug data includes a skeleton unit, a `.debug_info.dwo` compile unit, DWO string and abbrev sections, `.debug_loclists.dwo`, `.debug_rnglists.dwo`, `.debug_addr`, GNU pubnames/pubtypes, `DW_TAG_call_site` for the helper tail call, and range-based metadata for `main`. The address table includes `x`, `y`, `.Lfunc_begin0`, and `.Ltmp2`.

## Control flow
`use` increments `*x` by 4 and decrements `*y` by 2. `main` stores `argc` into `x`, computes `argc + 3` into `y`, and tail-jumps to `_Z6helperii@PLT`. The source comment shows a disabled call to `use`, but the generated `main` does not call it.

## Dependencies
The file depends on a linked helper definition, split-DWARF section semantics, address and range lists, and x86-64 tail-call conventions. It pairs with `dwarf5-df-call-site-change-low-pc-helper.s`.

## Integration points
BOLT must move or rewrite function addresses while keeping the skeleton unit, `.debug_addr`, DWO call-site `DW_AT_call_pc`, and range-list entries synchronized. This is the main test driver for call-site low-PC adjustment.

## Risks
The call-site PC is represented through an address-table index in split debug info. If BOLT updates only the skeleton low PC or only the address table, debuggers may see a stale call site. The unused `use` function also expands the range/address base, increasing indexing risk.

## Test/build signals
Expected signals are successful link with the helper, BOLT completion, a valid `main` tail-call call-site DIE after rewriting, and DWARF dumps showing adjusted low PC/ranges with intact DWO linkage and pubname records.
