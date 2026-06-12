# Research: sources/llvm-project/lldb/unittests/ObjectFile/ELF/CMakeLists.txt

## Purpose
Defines the `ObjectFileELFTests` target and stages ELF binary fixtures.

## Important APIs and Data Structures
`add_lldb_unittest`, `add_unittest_inputs`, `test_inputs`, and link libraries for ELF object files, symtab symbol files, core, utility helpers, and LLVM testing support.

Parsed source signals:
- Includes: No C/C++ includes; this file is CMake build metadata.
- Local classes/structs: No local classes or structs.
- Local test-generation macros: No local preprocessor test macros.
- Test cases or build targets: `ObjectFileELFTests`

## Control Flow
The file compiles `TestObjectFileELF.cpp`, links the ELF and symtab plugins, declares three fixture files, and registers them as unittest inputs.

The file has 17 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: No C/C++ includes; this file is CMake build metadata.

Build-level dependencies visible from this file are: `ObjectFileELFTests`

## Integration Points
Connects ELF object-file behavior tests and their binary fixtures to the LLDB build.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
Fixture names must match runtime `GetInputFilePath` calls. Missing `SymbolFileSymtab` linkage changes symbol table behavior.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
CMake target is `ObjectFileELFTests`; staged inputs are `early-section-headers.so`, `liboffset-test.so`, and `offset-test.bin`.

Primary verification signal from this file: `ObjectFileELFTests`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
