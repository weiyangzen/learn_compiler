# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-df-dualcu-main.s

## Purpose
This file is the unoptimized main side of the dual-CU split-DWARF test. It defines `use`, `main`, globals `x` and `y`, and a call to external `_Z6helperii`, pairing with `dwarf4-df-dualcu-helper.s`.

## Important APIs/data structures
The executable symbols are `_Z3usePiS_`, `main`, `x`, and `y`. The skeleton CU names `main.dwo`, has DWO ID `4587139501222431648`, and uses `.debug_addr` entries for `x`, `y`, `_Z3usePiS_`, and `main`. The DWO CU describes globals, base and pointer types, `use` with two pointer parameters, and `main` with `argc`/`argv` stack-frame locations.

## Control flow
`use` builds a frame, loads pointers from stack slots, adds `4` to `*x`, subtracts `2` from `*y`, and returns. `main` initializes local frame slots, stores `argc` into global `x`, stores `argc + 3` into global `y`, calls `use(&x, &y)`, then calls `helper(x, y)` and returns its result.

## Dependencies
The file depends on the helper dual-CU object for `_Z6helperii`, and on split-DWARF v4 skeleton/DWO matching. Because the code is unoptimized and uses absolute `movabsq` addresses for `x` and `y`, assembler/linker relocation behavior is also part of the fixture.

## Integration points
This fixture exercises BOLT's ability to rewrite a linked binary containing separate main and helper split-DWARF CUs. It covers normal calls, global variable address-table entries, frame-based parameter locations, and the mapping from skeleton `DW_AT_GNU_addr_base` to DWO address-indexed attributes.

## Risks
The most important risk is desynchronizing `.debug_addr` indices from DWO low-PC and variable-location operands. Another risk is altering frame layout or function bounds without updating DWO frame-base and high-PC metadata, which can make the unoptimized debug experience inconsistent.

## Test/build signals
A valid build assembles and links with the helper fixture. Validation should show a `main.dwo` skeleton/DWO pair with matching DWO ID, address indices resolving to `x`, `y`, `use`, and `main`, and a `main` DIE whose final call targets the external helper symbol.
