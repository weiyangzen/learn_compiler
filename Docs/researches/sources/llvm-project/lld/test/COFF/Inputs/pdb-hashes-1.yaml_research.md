# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-hashes-1.yaml

## Purpose
I386 COFF YAML object containing CodeView type data plus a `.debug$H` hash section. It tests PDB type hash handling when hash information is present.

## Important APIs/Data Structures
Includes `.text`, `.data`, `.bss`, COMDAT `.text`, `.drectve`, `.debug$S`, `.debug$T`, `.debug$H`, and COMDAT debug sections. Symbols include `_main`, C++ constructor `??0Foo@NS@@QAE@H@Z`, unresolved `?func@NS@@YAHABUFoo@1@@Z`, and `@feat.00`.

## Control Flow
lld reads type records and their hash subsection, uses them during PDB TPI/IPI merging or deduplication, and resolves/diagnoses external C++ references as directed by the parent test.

## Dependencies
Depends on CodeView type hash parsing, PDB type merging, I386 COFF symbol handling, and C++ decorated name support.

## Integration Points
Paired with `pdb-hashes-2-missing.yaml` to compare behavior when type hash data is absent in another object.

## Risks
The hash section must match type records; editing either side independently can create invalid hash/type associations. C++ decorated symbols are exact test anchors.

## Test/Build Signals
Expected signals include successful PDB type merging using `.debug$H` and stable dump output for hashed type records and symbols.

