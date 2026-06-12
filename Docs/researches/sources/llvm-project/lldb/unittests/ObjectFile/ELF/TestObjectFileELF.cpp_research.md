# Research: sources/llvm-project/lldb/unittests/ObjectFile/ELF/TestObjectFileELF.cpp

## Purpose
Tests ELF object-file module specifications, section/symbol address consistency, synthesized entry-point symbols, ARM entry-point address class detection, and filtering of local mapping or `.L` symbols.

## Important APIs and Data Structures
`ObjectFileELF`, `SymbolFileSymtab`, `Module`, `ModuleSpecList`, `SectionList`, `Symbol`, `Address`, `UUID`, `TestFile::fromYaml`, `FileSystem`, and fixture lookup helpers.

Parsed source signals:
- Includes: `"Plugins/ObjectFile/ELF/ObjectFileELF.h"`, `"Plugins/SymbolFile/Symtab/SymbolFileSymtab.h"`, `"TestingSupport/SubsystemRAII.h"`, `"TestingSupport/TestUtilities.h"`, `"lldb/Core/Module.h"`, `"lldb/Core/ModuleSpec.h"`, `"lldb/Core/Section.h"`, `"lldb/Host/FileSystem.h"`, `"lldb/Host/HostInfo.h"`, `"lldb/Utility/DataBufferHeap.h"`, `"llvm/Support/Compression.h"`, `"llvm/Support/FileUtilities.h"`, `"llvm/Support/Path.h"`, `"llvm/Support/Program.h"`, `"llvm/Support/raw_ostream.h"`, `"llvm/Testing/Support/Error.h"`, `"gtest/gtest.h"`
- Local classes/structs: `ObjectFileELFTest`
- Local test-generation macros: No local preprocessor test macros.
- Test cases or build targets: `ObjectFileELFTest.SectionsResolveConsistently`, `ObjectFileELFTest.GetModuleSpecifications_EarlySectionHeaders`, `ObjectFileELFTest.GetModuleSpecifications_OffsetSizeWithNormalFile`, `ObjectFileELFTest.GetModuleSpecifications_OffsetSizeWithOffsetFile`, `ObjectFileELFTest.GetSymtab_SynthesizedEntryPointSymbol`, `ObjectFileELFTest.GetSymtab_NoSymEntryPointArmThumbAddressClass`, `ObjectFileELFTest.GetSymtab_NoSymEntryPointArmAddressClass`, `ObjectFileELFTest.SkipsLocalMappingAndDotLSymbols`

## Control Flow
Tests either generate ELF files from YAML or load staged binary inputs, construct modules/module specs, then verify sections, UUIDs, object offsets/sizes, entry addresses, synthesized symbols, and filtered local symbols.

The file has 430 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: `"Plugins/ObjectFile/ELF/ObjectFileELF.h"`, `"Plugins/SymbolFile/Symtab/SymbolFileSymtab.h"`, `"TestingSupport/SubsystemRAII.h"`, `"TestingSupport/TestUtilities.h"`, `"lldb/Core/Module.h"`, `"lldb/Core/ModuleSpec.h"`, `"lldb/Core/Section.h"`, `"lldb/Host/FileSystem.h"`, `"lldb/Host/HostInfo.h"`, `"lldb/Utility/DataBufferHeap.h"`, `"llvm/Support/Compression.h"`, `"llvm/Support/FileUtilities.h"`, `"llvm/Support/Path.h"`, `"llvm/Support/Program.h"`, `"llvm/Support/raw_ostream.h"`, `"llvm/Testing/Support/Error.h"`, `"gtest/gtest.h"`

Build-level dependencies visible from this file are: No CMake targets declared in this source file.

## Integration Points
Protects LLDB's ELF loader and symtab integration, including binary-in-archive offsets and architecture-specific entry-point classification.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
YAML fixtures encode exact ELF metadata; changing plugin symbol filtering or ARM Thumb address handling can affect multiple debugger features.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
Built by `ObjectFileELFTests`; uses staged inputs declared in the sibling CMake file and LLVM testing support.

Primary verification signal from this file: `ObjectFileELFTest.SectionsResolveConsistently`, `ObjectFileELFTest.GetModuleSpecifications_EarlySectionHeaders`, `ObjectFileELFTest.GetModuleSpecifications_OffsetSizeWithNormalFile`, `ObjectFileELFTest.GetModuleSpecifications_OffsetSizeWithOffsetFile`, `ObjectFileELFTest.GetSymtab_SynthesizedEntryPointSymbol`, `ObjectFileELFTest.GetSymtab_NoSymEntryPointArmThumbAddressClass`, `ObjectFileELFTest.GetSymtab_NoSymEntryPointArmAddressClass`, `ObjectFileELFTest.SkipsLocalMappingAndDotLSymbols`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
