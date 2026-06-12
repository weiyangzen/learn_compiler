# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-basic.s

## Purpose
This file is a minimal split-DWARF v4 fixture for BOLT. It contains a skeleton CU in `.debug_info`, a DWO CU in `.debug_info.dwo`, address table entries in `.debug_addr`, and public-name/type sections for two simple functions.

## Important APIs/data structures
The executable symbols are `_Z3foov` and `main`; `main` calls `_Z3foov`. The skeleton CU carries `DW_AT_GNU_dwo_name`, `DW_AT_GNU_dwo_id`, `DW_AT_GNU_addr_base`, low/high PC bounds, and `DW_AT_stmt_list`. The DWO CU uses `DW_FORM_GNU_addr_index` for function low PCs and `DW_FORM_GNU_str_index` through `.debug_str_offsets.dwo`.

## Control flow
`_Z3foov` returns zero. `main` sets up a frame, calls `_Z3foov`, tears down the frame, and returns. The DWO debug tree mirrors this with two subprogram DIEs and a base type `int`.

## Dependencies
The input depends on split-DWARF v4 GNU extensions, specifically `.debug_info.dwo`, `.debug_abbrev.dwo`, `.debug_str.dwo`, `.debug_str_offsets.dwo`, `.debug_addr`, and GNU pubnames/pubtypes. Consumers must match the skeleton CU and DWO CU by the same DWO ID.

## Integration points
This is a baseline input for BOLT split-DWARF tests. It exercises address-index rewriting in `.debug_addr`, synchronization between skeleton and DWO units, and preservation of public names/types through BOLT's debug-info update path.

## Risks
The DWO address indices are positional: `_Z3foov` uses index `0`, and `main` uses index `1`. Adding entries or reordering `.debug_addr` without updating the DWO DIE operands will corrupt low-PC resolution. The skeleton high PC spans from `.Lfunc_begin0` to `.Lfunc_end1`, so function-layout changes need consistent bounds updates.

## Test/build signals
Build should succeed with DWARF v4 split-DWARF assembly. Validation should show matching skeleton/DWO IDs, two address-table entries, low PCs resolving to `_Z3foov` and `main`, and public-name entries for both functions plus public type `int`.
