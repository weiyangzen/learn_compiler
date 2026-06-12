# Research: sources/llvm-project/lld/test/COFF/Inputs/comdat-llvm.yaml

## Purpose
Models an LLVM-produced COFF COMDAT object for same-size selection tests.

## Important APIs/Data Structures
Defines `.rdata$mysymbol` as a one-byte `IMAGE_SCN_LNK_COMDAT` section with checksum, section number 1, `IMAGE_COMDAT_SELECT_SAME_SIZE`, and external `mysymbol`.

## Control Flow
`yaml2obj` emits the LLVM-shaped object; tests compare or merge it with the binutils-shaped counterpart.

## Dependencies
Depends on COFF YAML COMDAT representation and `yaml2obj`.

## Integration Points
Integrated into tests checking compatibility across object producers.

## Risks
Checksum, alignment, and section-definition number distinguish this fixture from the binutils variant; changing them weakens coverage.

## Test/Build Signals
Signals are YAML conversion and linker checks for same-size COMDAT acceptance or diagnostics.
