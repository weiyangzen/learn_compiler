# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/class-type-nullptr-deref.s

## Purpose
This test verifies LLDB does not dereference a null type pointer after class-type pointer creation fails for invalid `DW_TAG_ptr_to_member_type` references.

## Important APIs/Data Structures
The assembly defines global `x` and a DWARF variable whose type is a pointer-to-member DIE with invalid `DW_AT_type` and `DW_AT_containing_type` references (`0xdeadbeef`).

## Control Flow
The object is assembled, LLDB runs `target variable x`, and FileCheck expects an invalid-type diagnostic rather than a crash.

## Dependencies
It depends on x86_64 Linux assembly, LLDB variable/type import, and FileCheck.

## Integration Points
The test targets SymbolFileDWARF error handling around member-pointer type construction and downstream variable display.

## Risks
The core regression is a null dereference, so any refactor that assumes type creation succeeds can reintroduce a crash.

## Test and Build Signals
Success is `invalid type: cannot determine size`.
