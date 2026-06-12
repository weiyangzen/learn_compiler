# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-split-dwarf-no-address-main.s

## Purpose

This fixture is the main-side split-DWARF input for a no-address helper scenario. The source defines `use(int *, int *)`, globals `x` and `y`, and `main`, which updates the globals, calls `use`, and returns `x + helper(y)`. Its purpose is to supply normal address-bearing split-DWARF metadata around a cross-object call to a helper object whose debug metadata is intentionally missing address attributes.

## Important APIs/Data Structures

The emitted code symbols include `_Z3usePiS_`, `main`, and global objects `x` and `y`. The skeleton `.debug_info` compile unit has `DW_AT_GNU_dwo_name`, `DW_AT_GNU_dwo_id`, direct low-PC/high-PC coverage from `.Lfunc_begin0` to `.Lfunc_end1`, and `DW_AT_GNU_addr_base`.

The `.debug_info.dwo` unit describes `use`, `main`, formal parameters, global variables, an external helper declaration, pointer types, and base types. DWO low-PC attributes use address indexes for `use` and `main`, backed by `.debug_addr` entries for `.Lfunc_begin0`, `.Lfunc_begin1`, `x`, and `y`. Public names include `main`, `x`, and `y`.

## Control Flow

`_Z3usePiS_` loads `*x`, adds 4, stores it back, then loads `*y`, subtracts 2, stores it back, and returns. `main` stores `argc` into `x`, stores `argc + 3` into `y`, calls `use(&x, &y)`, loads `y`, calls external `_Z6helperi`, adds `x`, and returns.

The debug flow uses the skeleton address base to let the DWO resolve code and data addresses. It also has to represent the external helper declaration without owning the helper's implementation DIE.

## Dependencies

The fixture depends on x86-64 ELF code/data sections, external symbol `_Z6helperi`, DWARF v4 split-DWARF sections, `.debug_addr`, GNU public name/type sections, and line tables. It is meant to be combined with the no-address helper fixture.

## Integration Points

This file integrates with cross-object split-DWARF tests where one unit has normal address data and the other deliberately lacks it. It tests address-table rewriting for both code and global data, plus call relocation against a helper defined in another object.

## Risks

A debug rewriter can correctly handle this main object but still fail the overall test if it assumes the helper object has matching address metadata. Data address entries for `x` and `y` must be preserved separately from code addresses. The function range in the skeleton spans from the first function to the end of `main`, so consumers must avoid treating it as a single function body.

## Test/Build Signals

Expected signals are two function symbols, global objects `x` and `y`, a skeleton DWO name of `main.dwo`, a `DW_AT_GNU_addr_base`, DWO low-PC address indexes for `use` and `main`, and public names for `main`, `x`, and `y`. Combined assembly/link tests should resolve the helper call externally.
