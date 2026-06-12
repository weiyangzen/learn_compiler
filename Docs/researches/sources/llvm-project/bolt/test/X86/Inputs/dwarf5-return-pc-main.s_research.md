# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-return-pc-main.s

## Purpose
This file is the standard DWARF v5 return-PC main input. It tests call-site metadata where `DW_AT_call_return_pc` is represented through the address table rather than as a direct address.

## Important APIs/Data Structures
Runtime symbols are `_Z3usev`, `main`, and global `fooVar0`; `_Z4foo0i` is an external callee. `.debug_loclists` has three entries for `argc`, `argv`, and `x`, using `DW_OP_entry_value` after the call path changes live registers. The debug DIE tree includes a lexical block, an inlined `use`, a `DW_TAG_call_site`, and a `DW_TAG_call_site_parameter`.

## Control Flow
`_Z3usev` increments `fooVar0`. `main` initializes return value zero, branches around the body if `argc != 5`, otherwise increments `fooVar0`, calls `_Z4foo0i`, adds five, restores the stack, and returns.

## Dependencies
The input depends on DWARF v5 call-site DIEs, loclists, `DW_FORM_addrx` address references, `.debug_addr` entries for `fooVar0`, function starts, block start `.Ltmp4`, and call return `.Ltmp7`.

## Integration Points
It integrates with the return-PC helper that defines `_Z4foo0i`. BOLT must update the address table entry used by `DW_AT_call_return_pc` when the call site is moved and keep call-site parameter metadata attached to the right call.

## Risks
The call-site return PC is an index into `.debug_addr`; if address-table rewriting changes entry order without updating DIE operands, the call-site metadata will silently point to the wrong address. Loclist ranges also span both pre-call and post-call register states.

## Test/Build Signals
A valid build should show `_Z3usev`, `main`, `fooVar0`, a `.debug_loclists` offset table with three entries, a call to `_Z4foo0i`, and `.debug_addr` including `.Ltmp7`. A post-BOLT DWARF dump should preserve `DW_AT_call_return_pc` as an addrx-resolved return address.
