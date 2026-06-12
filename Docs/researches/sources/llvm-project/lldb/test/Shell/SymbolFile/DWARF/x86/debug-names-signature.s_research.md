# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug-names-signature.s

## Purpose
This assembly test checks LLDB lookup of a variable whose type is reached through a DWARF v5 `.debug_names` entry and a type signature reference. It verifies that name-index lookup can resolve `s` and reconstruct the signed structure type.

## Important APIs/Data Structures
The file hand-builds `.debug_abbrev`, `.debug_info`, `.debug_str`, and `.debug_names`. The central data structures are a `DW_TAG_variable` named `s`, a `DW_TAG_structure_type` named `Struct`, a member DIE, and `.debug_names` index records that map names to DIE offsets/signatures.

## Control Flow
`llvm-mc` assembles the object. LLDB runs `target variable s`, which must consult debug info and accelerator data, resolve the structure DIE, find the member, and print the initialized object value as `(Struct) s = (member = 47)`.

## Dependencies
Depends on `llvm-mc`, LLDB batch command execution, FileCheck, ELF x86_64 object semantics, and LLDB's DWARF v5 `.debug_names` implementation.

## Integration Points
Integrates the manual accelerator table with LLDB variable lookup, DIE resolution, type construction, and expression/value printing. It specifically exercises signature-bearing debug-name entries rather than pure compile-unit-local references.

## Risks
The risk area is stale or malformed signature handling: LLDB might find the name but fail to connect it to the type, or parse the member incorrectly. Because the DWARF is handwritten, small offset changes can invalidate table entries.

## Test and Build Signals
The build signal is successful assembly. The test signal is FileCheck seeing `target variable s` followed by `(Struct) s = (member = 47)`.
