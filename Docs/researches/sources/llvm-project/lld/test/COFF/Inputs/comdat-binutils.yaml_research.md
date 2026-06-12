# Research: sources/llvm-project/lld/test/COFF/Inputs/comdat-binutils.yaml

## Purpose
Models a binutils-produced COFF COMDAT object for same-size selection tests.

## Important APIs/Data Structures
Defines `.rdata$mysymbol` with `IMAGE_SCN_LNK_COMDAT`, alignment 16, data value 42, section definition `Selection: IMAGE_COMDAT_SELECT_SAME_SIZE`, and external `mysymbol`.

## Control Flow
`yaml2obj` emits the object; linker tests combine it with another COMDAT producer to compare LLVM and binutils metadata shapes.

## Dependencies
Depends on COFF YAML COMDAT fields and `yaml2obj`.

## Integration Points
Used by COMDAT selection compatibility tests.

## Risks
The `Number: 0` and checksum values mimic binutils and are part of the compatibility case; normalizing them may remove intended coverage.

## Test/Build Signals
Signals are YAML conversion and linker diagnostics or symbol-selection checks.
