# Research: sources/llvm-project/lldb/unittests/ObjectFile/PECOFF/TestSectionSize.cpp

## Purpose
This unit test checks that PE/COFF section reads honor a section's `VirtualSize` rather than returning file-alignment padding from `SizeOfRawData`. The concrete scenario uses a `swiftast` section with 496 bytes of virtual content and 512 bytes of raw storage.

## Important APIs and Data Structures
The test uses `TestFile::fromYaml`, `Module`, `ObjectFile`, `SectionList`, `SectionSP`, and `DataExtractor`. `SubsystemRAII<FileSystem, ObjectFilePECOFF>` initializes the minimum subsystems needed for PECOFF object-file loading.

## Control Flow
The test constructs a YAML COFF image, creates a module, obtains the object file and section list, scans sections for `swiftast`, reads that section through `ObjectFile::ReadSectionData`, and checks the resulting byte size.

## Dependencies
Dependencies are LLDB's PECOFF object plugin, module and section abstractions, testing YAML utilities, LLVM expected matchers, and GoogleTest.

## Integration Points
This file verifies the boundary between PECOFF section metadata parsing and generic LLDB section-data extraction. It protects consumers such as Swift AST readers from seeing zero-padding bytes as real section payload.

## Risks
The test focuses on one initialized-data section shape. Other combinations, such as zero virtual size or executable sections, are not represented here.

## Test/Build Signals
The `NoAlignmentPadding` test passes only when `ReadSectionData` returns 496 bytes for the synthetic `swiftast` section, not the 512-byte raw file-aligned size.
