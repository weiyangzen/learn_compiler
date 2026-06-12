# Research: sources/llvm-project/lldb/unittests/SymbolFile/PDB/CMakeLists.txt

## Purpose
This CMake file defines the `SymbolFilePDBTests` LLDB unit-test target and registers prebuilt PDB/EXE inputs required by those tests.

## Important APIs/Data Structures
The build APIs are `add_lldb_unittest` and `add_unittest_inputs`. The target compiles `SymbolFilePDBTests.cpp`, links LLVM `Support` and `DebugInfoPDB`, and links LLDB plugins for PE/COFF, Windows platform, DWARF, PDB, and Clang type systems. `test_inputs` includes `test-pdb.exe`, `test-pdb.pdb`, `test-pdb-types.exe`, and `test-pdb-types.pdb`.

## Control Flow
CMake configures the test executable, its dependencies, and the input-copy step. Runtime tests then locate these input files through LLDB test support.

## Dependencies
It depends on the PDB plugin, DIA-capable PDB reader paths where enabled, PE/COFF object-file support, Windows platform plugin support, and LLVM PDB components.

## Integration Points
This is the build integration for PDB symbol-file tests. The input registration is critical because `SymbolFilePDBTests.cpp` expects generated binaries and PDB files in the test input location.

## Risks
Dropping plugin link libraries can cause symbol-file selection or type-system initialization failures. Missing input registration causes runtime file-not-found failures even when the test target builds.

## Test/Build Signals
Signals include successful target configuration, link, and runtime discovery of the four registered input artifacts. PDB test failures may reflect missing build dependencies or absent inputs.
