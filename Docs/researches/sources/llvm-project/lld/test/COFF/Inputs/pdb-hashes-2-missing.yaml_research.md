# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-hashes-2-missing.yaml

## Purpose
I386 COFF YAML object similar to the PDB hash fixture but lacking a `.debug$H` type hash section. It tests fallback behavior when hashes are missing.

## Important APIs/Data Structures
Contains `.text`, `.data`, `.bss`, `.drectve`, `.debug$S`, `.debug$T`, symbols `?func@NS@@YAHABUFoo@1@@Z` and `@feat.00`, but no `.debug$H` section.

## Control Flow
lld ingests CodeView type records without precomputed hash data and must still merge or emit PDB type information correctly, typically using slower structural hashing/fallback logic.

## Dependencies
Depends on CodeView type parsing, PDB TPI/IPI merge fallback paths, and I386 COFF symbol resolution.

## Integration Points
Companion to `pdb-hashes-1.yaml` for tests comparing present versus missing type hashes.

## Risks
Adding `.debug$H` would eliminate the missing-hash path. Type record changes may also alter expected fallback merge results.

## Test/Build Signals
Expected checks show successful link/PDB generation despite absent hash data and correct type/symbol output for the C++ function fixture.

