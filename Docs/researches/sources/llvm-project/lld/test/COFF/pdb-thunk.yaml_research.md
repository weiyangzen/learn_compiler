# Research: sources/llvm-project/lld/test/COFF/pdb-thunk.yaml

## Purpose
Guards against dropping CodeView vtable thunk symbol records while producing a PDB from C++ debug information.

## Important APIs/Data Structures
`yaml2obj`, `lld-link -dll -debug`, `llvm-pdbutil dump -symbols`, CodeView `S_THUNK32`, `S_END`, and C++ virtual dispatch debug records.

## Control Flow
The large YAML object, generated from a small C++ inheritance example, is linked as a debug DLL. The PDB symbol dump is checked for an `S_THUNK32` record followed by its ending scope marker.

## Dependencies
Uses COFF YAML, CodeView symbol-stream preservation, PDB module emission, and DLL/no-entry linking.

## Integration Points
Protects the PDB conversion path for compiler-emitted thunk scopes that appear in C++ class layout and virtual function code.

## Risks
Skipping thunk records can unbalance the symbol scope stack and corrupt later symbol parsing in debuggers.

## Test/Build Signals
The minimal signal is presence of `S_THUNK32` and `S_END` in the dumped PDB symbols.
