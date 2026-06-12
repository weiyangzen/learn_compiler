# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-return-pc-form-addr-main.s

## Purpose
This file is a manually modified variant of the return-PC DWARF v5 main input. It tests `DW_AT_call_return_pc` encoded with `DW_FORM_addr` instead of the more common address-index form.

## Important APIs/Data Structures
Runtime symbols are `_Z3usev`, `main`, and global `fooVar0`; external `_Z4foo0i` is declared in debug info and called from machine code. `.debug_loclists` has three entries for `argc`, `argv`, and local `x`. The call-site DIE has `DW_AT_call_origin`, `DW_AT_call_return_pc`, and a call-site parameter. The key manual change is a `.quad .Ltmp7` return-PC value.

## Control Flow
`use` increments `fooVar0`. `main` returns zero unless `argc == 5`; in the taken path it inlines the `use` increment, calls `_Z4foo0i` with `5`, adds `5` to the result, and returns.

## Dependencies
The file depends on DWARF v5 call-site DIEs, loclists, `.debug_addr`, direct address forms, x86-64 call/branch code, and string-offset tables. It also depends on the companion helper defining `_Z4foo0i`.

## Integration Points
BOLT must rewrite the direct `DW_FORM_addr` call-return PC when the call instruction moves. This file integrates with `dwarf5-return-pc-helper.s` as the callee provider and contrasts with `dwarf5-return-pc-main.s`, which uses an address-indexed return PC.

## Risks
Treating `DW_FORM_addr` like an addrx index would corrupt the call-site return PC. Conversely, forgetting to relocate the direct `.quad` leaves the call-site DIE pointing at stale code after binary rewriting.

## Test/Build Signals
Expected signals include assembly success, a call to `_Z4foo0i`, `.debug_loclists` with three entries, and a call-site DIE whose return PC is stored as a direct address. Post-rewrite validation should show the call return PC matching the instruction after the call.
