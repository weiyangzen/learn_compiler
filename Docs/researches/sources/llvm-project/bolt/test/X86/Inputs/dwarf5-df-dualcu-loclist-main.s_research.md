# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-df-dualcu-loclist-main.s

## Purpose
This optimized main fixture is the primary translation unit for the dual-CU location-list test. It models globals `x` and `y`, an inlineable `use(int *, int *)`, and `main` tail-calling `helper(x, y)` with optimized debug locations.

## Important APIs/Data Structures
The code symbols are `_Z3usePiS_` and `main`; data symbols are `x` and `y`; the external integration symbol is `_Z6helperii`. The key debug section is `.debug_loclists.dwo`, with separate location lists for `argc` and `argv` using register and `DW_OP_entry_value` expressions. The file also includes skeleton/DWO info, `.debug_addr`, string offsets, line data, and DIEs for globals, parameters, `use`, `main`, and a helper declaration/call site.

## Control Flow
`_Z3usePiS_` performs two direct memory updates: add four to `*x` and subtract two from `*y`. Optimized `main` stores `argc + 4` into `x`, stores `argc + 1` into `y`, moves the values into argument registers, and tail-calls `_Z6helperii`. Debug comments mark `main:argc`, `main:argv`, and inlined `use` parameter state.

## Dependencies
The fixture depends on x86-64 optimized code generation, C++ mangling for `_Z3usePiS_` and `_Z6helperii`, DWARF v5 split-DWARF location lists, address tables, and call-site DIE encoding. It depends on the helper fixture to define `_Z6helperii` during linking.

## Integration Points
It integrates with `dwarf5-df-dualcu-loclist-helper.s` to test multi-CU location-list rewriting. The tail call, helper declaration DIE, and address-indexed loclists are important BOLT integration surfaces because code layout changes can affect both call-site and variable-location ranges.

## Risks
The optimized `main` has compact instruction ranges; small source or assembly changes can alter `.Ltmp*` offsets used by loclists. The tail-call encoding and helper declaration are important to the test and should not be converted to a normal call without updating expected checks.

## Test/Build Signals
The command comment records `llc -O2` for `main.ll`. Passing signals include exported `main`, `_Z3usePiS_`, `x`, and `y`, an unresolved or linked `_Z6helperii`, two `.debug_loclists.dwo` offset entries, and BOLT preserving variable locations and call-site metadata across the main/helper CUs.
