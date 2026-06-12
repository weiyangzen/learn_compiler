# Research: sources/llvm-project/lld/test/COFF/pdb_char8_t.ll

## Purpose
Checks that the PDB type stream can represent LLVM IR using the CodeView builtin `char8_t` type.

## Important APIs/Data Structures
`llc -mtriple x86_64-windows-msvc`, `lld-link /debug`, `llvm-pdbutil dump -type-index=0x7c`, and CodeView builtin type index `char8_t`.

## Control Flow
LLVM IR is lowered to a COFF object, linked as a debug DLL, and the resulting PDB type index `0x7c` is dumped. The expected dump names the type as `char8_t`.

## Dependencies
Depends on LLVM CodeView type emission, LLD PDB type preservation, and PDB utility type-index formatting.

## Integration Points
Connects frontend/CodeGen support for C++20 character types to linker PDB output.

## Risks
Incorrect builtin-type mapping would make debuggers display `char8_t` as an older character or integer type.

## Test/Build Signals
The expected signal is `0x007C (char8_t) | char8_t` from `llvm-pdbutil`.
