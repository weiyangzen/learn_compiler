# Research: sources/llvm-project/lld/test/COFF/Inputs/generic.yaml

## Purpose
Provides a representative AMD64 COFF object in YAML form, including code, data, unwind, linker directive, CodeView symbol/type records, line tables, file checksums, string table data, and pdata relocations. It is a compact fixture for tests that need an object with both normal linkable sections and debug metadata.

## Important APIs/Data Structures
The key data structures are the `!COFF` YAML document, `header.Machine: IMAGE_FILE_MACHINE_AMD64`, section records for `.text`, `.data`, `.bss`, `.xdata`, `.drectve`, `.debug$S`, `.debug$T`, and `.pdata`, CodeView records such as `S_COMPILE3`, `S_GPROC32_ID`, `S_LOCAL`, def-range records, line/checksum/string subsections, LF type records, and COFF symbols including `main`.

## Control Flow
yaml2obj-style consumers materialize the sections, resolve relocations from debug and pdata records to `main`, `.text`, and `.xdata`, then lld can link the object while either consuming or preserving debug information. The `.drectve` payload injects default library directives during linker option processing.

## Dependencies
Depends on LLVM's COFF YAML schema, CodeView record parsing, AMD64 relocation semantics, and lld-link support for `.drectve`, pdata/xdata, and PDB/debug ingestion.

## Integration Points
Used by COFF/PDB and generic-link tests as a prebuilt object fixture. It integrates with `yaml2obj`, `lld-link`, `llvm-readobj`, and PDB validation tools that inspect symbol, section, and debug output.

## Risks
The file is byte-precise: changing section data, type indexes, relocation offsets, or CodeView record sizes can silently invalidate downstream FileCheck expectations. The embedded Windows path and compiler version are part of debug identity and may be asserted by tests.

## Test/Build Signals
Build/test signals are successful YAML-to-OBJ conversion, lld-link accepting the object without malformed debug/unwind errors, and readobj/pdb checks showing expected `main`, section layout, CodeView records, and pdata relocations.

