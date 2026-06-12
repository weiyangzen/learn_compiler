# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/Inputs/inline_sites.s

## Purpose
This generated-style assembly fixture encodes CodeView inline-site debug records for NativePDB tests involving inline functions in namespaces and classes.

## Important APIs/data structures
The comments describe `main`, `Namespace1::foo`, `Class1::bar`, and `Namespace2::Class2::func`. The assembly emits `.debug$S` and `.debug$T` records such as `S_COMPILE3`, procedure records, inline-site records, and type records.

## Control flow
The fixture is assembled and linked by consumer tests. It provides debug metadata rather than source-level execution behavior.

## Dependencies
It depends on `llvm-mc`/COFF assembly support and PDB-generation consumers such as `lld-link`.

## Integration points
It feeds LLDB NativePDB inline-site parsing, call-site attribution, inline stack reconstruction, and local variable display inside inlined functions.

## Risks
CodeView record sizes and offsets are fragile; small edits can corrupt subsequent records or detach inline sites from their parent procedures.

## Test/build signals
Downstream tests should observe inline call stacks or inline function metadata corresponding to the commented source model.
