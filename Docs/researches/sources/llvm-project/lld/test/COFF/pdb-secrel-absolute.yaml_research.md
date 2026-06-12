# Research: sources/llvm-project/lld/test/COFF/pdb-secrel-absolute.yaml

## Purpose
Validates CodeView debug relocation behavior for `.secrel32` and `.secidx` references to an absolute control-flow-guard table symbol.

## Important APIs/Data Structures
`yaml2obj`, `lld-link -debug`, `llvm-pdbutil dump -globals`, `S_GDATA32`, `.secrel32`, `.secidx`, and `__guard_fids_table`.

## Control Flow
The YAML object is linked with debug info and the resulting PDB globals are inspected. The test expects LLD to translate the relocated global data record to a concrete PDB address.

## Dependencies
Depends on synthetic CFG symbols, CodeView debug subsection relocation, and PDB global stream writing.

## Integration Points
Connects load-config/control-flow-guard linker-generated symbols with PDB debug records used by MSVC-compatible tooling.

## Risks
Treating these debug relocations like ordinary invalid absolute SECREL relocations would reject real CRT-style inputs.

## Test/Build Signals
The checked signal is an `S_GDATA32` record for `__guard_fids_table` at `0003:0000`.
