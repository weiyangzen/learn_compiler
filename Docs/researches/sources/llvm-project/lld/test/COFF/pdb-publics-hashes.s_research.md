# Research: sources/llvm-project/lld/test/COFF/pdb-publics-hashes.s

## Purpose
Verifies that PDB public-symbol hashing handles an eight-byte COFF symbol name without reading past the fixed symbol-name field.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -pdb -debug`, `llvm-pdbutil dump -publics -public-extras`, PDB public symbol hash buckets, and COFF short symbol names.

## Control Flow
The assembly defines public names chosen so an incorrect null-terminated read would hash two symbols into the same bucket. The linked PDB publics stream is dumped and checked for distinct bucket offsets.

## Dependencies
Depends on x86_64 COFF symbol-table parsing, PDB publics stream construction, and hash-bucket serialization.

## Integration Points
Covers the handoff from COFF symbol names to the PDB publics hash table used by debuggers and profile-guided symbol lookup.

## Risks
Reading beyond the eight-byte name field can make hashing data-dependent on adjacent symbol-table bytes and produce unstable or colliding public records.

## Test/Build Signals
FileCheck expects three separate hash bucket entries and the link must produce a debug PDB.
