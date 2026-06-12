# Research: sources/llvm-project/lld/test/COFF/Inputs/combined-resources.yaml

## Purpose
Defines a COFF object containing a populated `.rsrc` tree for resource-merging tests.

## Important APIs/Data Structures
Includes AMD64 header, one writable/readable initialized `.rsrc` section with resource directory/data bytes, relocations back to `.rsrc`, and a static `.rsrc` symbol.

## Control Flow
The YAML is converted to an object and linked with resource companions; relocations make internal resource directory pointers image-relative.

## Dependencies
Depends on COFF YAML, PE resource directory layout, and `yaml2obj`.

## Integration Points
Integrated into tests that verify lld merges or preserves Windows resources.

## Risks
The binary resource payload encodes offsets and strings; small byte edits can corrupt the tree. Relocation addresses must match encoded directory fields.

## Test/Build Signals
Signals include successful YAML conversion and resource inspection checks after linking.
