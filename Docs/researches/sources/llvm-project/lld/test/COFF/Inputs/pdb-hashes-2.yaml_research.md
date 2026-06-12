# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-hashes-2.yaml

## Purpose
This COFF YAML fixture models a 32-bit i386 object with CodeView debug information, type records, line records, file checksum data, and a `.debug$H` hash section. It is suited to tests that verify LLD's PDB type hashing and symbol/type merging behavior for a namespaced C++ type and function.

## Important APIs/Data Structures
The fixture uses YAML COFF object structures: `header`, `sections`, `Subsections`, `Types`, `Relocations`, and `symbols`. The important CodeView records are `S_COMPILE3`, `S_GPROC32_ID`, `S_LOCAL`, `S_DEFRANGE_REGISTER_REL`, `S_UDT`, `LF_STRUCTURE`, `LF_FIELDLIST`, `LF_MFUNCTION`, `LF_UDT_SRC_LINE`, and `LF_FUNC_ID`. The `.debug$H` section is the key data structure for type hash coverage.

## Control Flow
The object defines `.text` bytes for `?func@NS@@YAHABUFoo@1@@Z`, then describes that code through `.debug$S` symbol records and line tables. The type stream introduces `NS::Foo`, its members, constructor method metadata, source-line association, and the function id for `func`. Relocations bind debug records and line records back to `.text` and the mangled function symbol.

## Dependencies
The fixture depends on COFF YAML decoding, CodeView symbol/type parsing, i386 relocation handling, and PDB type hash handling. It embeds default library directives for `libcmt.lib` and `oldnames.lib`, though those directives are part of the object metadata rather than the central debug payload.

## Integration Points
This file integrates with PDB generation tests that need a second or alternate hash-bearing object. LLD must consume `.debug$S`, `.debug$T`, and `.debug$H` together, preserve source path/checksum data, and resolve `IMAGE_REL_I386_*` relocations against `.text` and the C++ function symbol.

## Risks
The file is sensitive to CodeView type indices, hash bytes, and relocation offsets. Small edits can invalidate the relationship between `S_UDT`, `LF_STRUCTURE`, `LF_UDT_SRC_LINE`, and `S_GPROC32_ID`. The i386 machine type also means relocation assumptions differ from the AMD64 fixtures nearby.

## Test/Build Signals
Useful validation signals are successful YAML-to-COFF materialization, no relocation failures for the mangled function, correct parsing of `.debug$H`, and stable PDB output for `NS::Foo`, `NS::func`, file checksum `59DFAC75D18675AED1AD169FE316317E`, and the line records for `obj2.cpp`.
