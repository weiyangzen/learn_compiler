# Research: sources/llvm-project/lld/test/COFF/pdb-invalid-func-type.yaml

## Purpose
Validates graceful handling of an `S_GPROC32_ID` record whose referenced function type index is invalid, a situation that can occur when type-server debug information cannot be loaded.

## Important APIs/Data Structures
`yaml2obj`, `lld-link -debug`, `llvm-pdbutil dump -symbols`, `S_GPROC32_ID`, `S_GPROC32`, `S_FRAMEPROC`, and `S_END`.

## Control Flow
The YAML fixture is converted to an object, linked into a debug executable and PDB, then inspected. The expected output shows the procedure and frame records surviving translation rather than being dropped.

## Dependencies
Uses CodeView symbol scope handling, PDB symbol-stream serialization, and the linker debug-info merger.

## Integration Points
Protects PDB generation for malformed or incomplete type information while maintaining module symbol stream balance.

## Risks
Dropping only the bad procedure symbol would leave nested symbol scopes unbalanced; failing hard would prevent links that MSVC-compatible tooling should tolerate.

## Test/Build Signals
The FileCheck symbol dump is the build signal: `main`, `S_FRAMEPROC`, and `S_END` must all be present.
