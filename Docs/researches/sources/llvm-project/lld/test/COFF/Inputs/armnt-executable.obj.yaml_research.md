# Research: sources/llvm-project/lld/test/COFF/Inputs/armnt-executable.obj.yaml

## Purpose
Defines a minimal ARMNT COFF object in YAML form with a `.text` section and `mainCRTStartup` symbol.

## Important APIs/Data Structures
Contains `IMAGE_FILE_MACHINE_ARMNT`, one executable/readable `.text` section with Thumb return bytes `7047`, a static section symbol, and external function symbol `mainCRTStartup`.

## Control Flow
`yaml2obj` materializes the object, then COFF linker tests can link it as a minimal ARM executable input.

## Dependencies
Depends on LLVM COFF YAML schema and `yaml2obj`.

## Integration Points
Feeds ARMNT executable tests without requiring an assembler in the test step.

## Risks
Section characteristics include legacy flags; altering them can change machine detection or executable-section handling. Symbol value and section number must match the raw bytes.

## Test/Build Signals
Test signal is successful `yaml2obj` conversion and subsequent lld-link/llvm-readobj checks for ARM output.
