# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/DW_AT_declaration-with-children.s

## Purpose
This test covers forward-declared structures marked with `DW_AT_declaration` even when they contain child DIEs, a pattern produced by debug-info limiting and type homing.

## Important APIs/Data Structures
The assembly defines variables `a`, `b1`, and `c1`, with DWARF cases for an incomplete `A` that has children, an incomplete `B` containing a complete nested `B::B1`, and an incomplete `C` containing a typedef `C::C1`.

## Control Flow
`split-file` creates an LLDB command file and assembly file, `llvm-mc` assembles it, LLDB runs target-variable and expression commands with stop-on-error disabled, and FileCheck validates incomplete-type errors or successful nested-type values.

## Dependencies
It requires x86_64 Linux assembly, `split-file`, LLDB expression evaluation, and FileCheck.

## Integration Points
The file tests SymbolFileDWARF's type-completion policy, nested declaration handling, and expression parser import for types nested under incomplete parents.

## Risks
Naively treating any DIE with children as complete would make `A` appear valid. Conversely, refusing to inspect children of incomplete parents would break `B::B1` and `C::C1`.

## Test and Build Signals
Pass signals include `<incomplete type "A">`, an expression error for `a`, `(B::B1)` with `ptr = 0x00000000baadf00d`, and `(C::C1)` value output.
