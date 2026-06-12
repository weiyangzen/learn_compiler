# Research: sources/llvm-project/lld/test/COFF/Inputs/combined-resources-2.yaml

## Purpose
Defines a COFF resource object with debug CodeView data and split `.rsrc$01`/`.rsrc$02` sections for resource-combining tests.

## Important APIs/Data Structures
Contains AMD64 header, `.debug$S` subsections, resource directory/data sections, relocations to `$R...` symbols, and resource string/data payloads.

## Control Flow
Converted by `yaml2obj`, then linked with another resource object so lld can merge resource trees and apply `ADDR32NB` relocations.

## Dependencies
Depends on LLVM COFF YAML, CodeView subsection schema, resource section conventions, and `yaml2obj`.

## Integration Points
Used by COFF resource-combination tests, especially cases with multiple resource inputs and debug metadata.

## Risks
Large hex payloads are fragile: offsets, relocations, and symbol names must remain synchronized. Editing visible strings without updating sizes can invalidate the object.

## Test/Build Signals
Signals are `yaml2obj` success and linker/llvm-readobj checks for combined `.rsrc` layout and debug records.
