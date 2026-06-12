# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-dwarf4-monolithic-main.s

## Purpose
This is the main DWARF v5 input for a monolithic mixed DWARF v4/v5 BOLT test. It defines local code plus calls to `foo0`, `foo1`, and `foo2`, combining v5 range lists, location lists, address indexes, call-site entries, and external declarations that are satisfied by the helper files.

## Important APIs/Data Structures
The exported functions are `_Z3usePiS_` and `main`. External integration is through `_Z4foo0i`, `_Z4foo1i`, and `_Z4foo2i`. Debug structures include `.debug_loclists` with three entries, `.debug_info` version 5, `.debug_rnglists` with multiple range-list entries, `.debug_str_offsets`, `.debug_addr`, and `.debug_line`. Key DIE kinds include compile unit, subprogram, formal parameter, variable, inlined subroutine, call site, and call-site parameter.

## Control Flow
`_Z3usePiS_` stores the sum of two integer arguments through the first pointer and returns. `main` allocates stack space, initializes locals, calls `_Z3usePiS_`, calls each helper function, accumulates results, and returns. The debug info tracks concrete functions, abstract origins, inlined ranges, and call-site return PCs through address-table indexes.

## Dependencies
The file depends on the three helper inputs for `_Z4foo0i`, `_Z4foo1i`, and `_Z4foo2i`. It also depends on x86-64 ELF assembly, DWARF v5 `.debug_rnglists` and `.debug_loclists`, and address table relocation through `.debug_addr`.

## Integration Points
This is the central file for testing BOLT monolithic debug rewriting across mixed DWARF versions. The most important integration points are cross-CU function references, the CU-level `DW_AT_ranges`, subprogram low/high PC pairs, loclist/rnglist bases, and call-site metadata for helper calls.

## Risks
Risks include corrupting range-list indexes when code layout changes, desynchronizing `.debug_addr` indexes from `DW_FORM_addrx` users, losing call-site parameter expressions, or rewriting the v5 CU in a way that breaks adjacent v4 helper CUs. Because this file references external helpers by name, symbol resolution and distinct helper DIEs must remain stable.

## Test/Build Signals
The file has no inline `RUN` or `CHECK` commands. Expected build signals are successful assembly and link with the helper files, `.debug_info` version 5, valid `.debug_rnglists` and `.debug_loclists` headers, and debug dumps that still show `main`, `_Z3usePiS_`, `foo0`, `foo1`, and `foo2` relationships after rewriting.
