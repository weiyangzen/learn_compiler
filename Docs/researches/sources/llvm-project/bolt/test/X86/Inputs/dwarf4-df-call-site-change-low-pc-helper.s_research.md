# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-call-site-change-low-pc-helper.s

## Purpose
This helper split-DWARF fixture defines globals `z` and `d` plus `_Z6helperii`, and is used with a main object to test BOLT updates to call-site low-PC references. The focus is optimized split-DWARF debug info with location lists and address-index references.

## Important APIs/data structures
The code exports `_Z6helperii`, `z`, and `d`. The DWO CU describes global variables `z` and `d`, an `int` type, and the `helper` subprogram. `.debug_loc.dwo` entry `.Ldebug_loc0` tracks parameter `z_`, first in `%rdi` and later as `DW_OP_GNU_entry_value`. `.debug_addr` indexes `z`, `d`, `.Lfunc_begin0`, and `.Ltmp1`.

## Control flow
`helper` copies `d_` to `%eax`, adds `z_` to global `z`, adds the old global `d` to `%eax`, stores both globals, multiplies, and returns. The debug labels around `.Ltmp1` split parameter-location state after the first global update.

## Dependencies
The file depends on split-DWARF v4 GNU forms, external linkage for `z`, `d`, and `_Z6helperii`, and BOLT support for `.debug_loc.dwo` lists that use address-table indices plus offsets. It is intended to be linked with the main fixture that tail-calls this helper.

## Integration points
The paired main file contains a `DW_TAG_GNU_call_site` for a tail call to `helper`; this helper supplies the concrete callee definition. Together they stress whether BOLT can rewrite call-site low-PC address indices while preserving helper-side DWO locations and pubnames.

## Risks
The risk is positional coupling between `.debug_addr` indices and DWO operands. `.debug_loc.dwo` ranges also depend on `.Lfunc_begin0`, `.Ltmp1`, and `.Lfunc_end0`; changing code shape without corresponding range updates causes stale variable locations. BOLT low-PC changes must not desynchronize skeleton and DWO address bases.

## Test/build signals
The object should assemble under `llvm-mc -dwarf-version=4`. Debug validation should show `z`, `d`, and `helper` in GNU pubnames, a `helper` DWO subprogram with valid `DW_AT_low_pc` address index, and a usable location list for `z_`.
