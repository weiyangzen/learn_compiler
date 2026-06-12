# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_OP_deref_size_static_var.s

## Purpose
This Mach-O assembly test verifies that `DW_OP_deref_size` can read data for a static variable whose address is a file address/section offset rather than a resolved load address.

## Important APIs/Data Structures
The reduced assembly defines static union variable `ug`, a type-anchor, union `U` with bitfield children, and a variable location expression involving `DW_OP_deref_size`.

## Control Flow
The test assembles a Mach-O object, runs `target variable ug`, then runs `image lookup --verbose --address 0x0`; FileCheck validates variable display and that image lookup produces a module summary.

## Dependencies
It requires x86_64 Apple Mach-O support, LLDB memory/expression evaluation, and FileCheck.

## Integration Points
The test exercises `DWARFExpression::Evaluate`, Target memory reading by file address/section offset, and ValueObject rendering of a union with bitfields.

## Risks
Address-kind handling is subtle: using only load-address reads will fail for unlaunched object files. Formatting of anonymous union members can also affect checks.

## Test and Build Signals
Success includes `(U) ug` with `raw = 0` and decoded zero bitfields, plus a valid image lookup summary.
