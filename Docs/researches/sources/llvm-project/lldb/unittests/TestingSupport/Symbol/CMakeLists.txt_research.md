# Research: sources/llvm-project/lldb/unittests/TestingSupport/Symbol/CMakeLists.txt

## Purpose
This CMake file defines symbol-oriented LLDB unit-test helper infrastructure.

## Important APIs/Data Structures
The primary target is `lldbSymbolHelpers`, built from `YAMLModuleTester.cpp`. It links LLVM `ObjectYAML` and LLDB libraries for core, host, Clang expression/type-system support, ELF object files, DWARF symbols, and utility helpers.

## Control Flow
The directory is excluded from the default build, then `add_lldb_library` declares the helper library and attaches its link dependencies.

## Dependencies
Dependencies include `lldbCore`, `lldbHost`, `lldbPluginExpressionParserClang`, `lldbPluginObjectFileELF`, `lldbPluginSymbolFileDWARF`, `lldbPluginTypeSystemClang`, `lldbUtilityHelpers`, and `LLVMTestingSupport`.

## Integration Points
DWARF, symbol, and Clang type-system unit tests can link this helper target to construct modules from YAML.

## Risks
The helper target has broad plugin dependencies; plugin initialization or target renames can break downstream tests.

## Test/Build Signals
Build failures generally indicate missing plugin targets, YAML object support, or unresolved `YAMLModuleTester` dependencies.
