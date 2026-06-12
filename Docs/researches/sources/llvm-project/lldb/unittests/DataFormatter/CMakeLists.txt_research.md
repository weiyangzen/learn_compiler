# Research: sources/llvm-project/lldb/unittests/DataFormatter/CMakeLists.txt

## Purpose
This CMake file defines the `LLDBFormatterTests` unit-test target for LLDB data formatter coverage. It includes `FormatManagerTests.cpp` plus other formatter-related tests in the same directory.

## Important APIs/data structures
The build APIs are `add_lldb_unittest`, `LINK_COMPONENTS`, and `LINK_LIBS`. The source list includes `FormatManagerTests.cpp`, `FormattersContainerTest.cpp`, `FormatterBytecodeTest.cpp`, `FormatterSectionTest.cpp`, and `StringPrinterTests.cpp`.

## Control flow
CMake adds the formatter test executable, links LLVM Support, and links LLDB libraries needed for core formatter, interpreter, ELF object-file, Linux platform, symtab symbol-file, symbol, target, utility, utility helpers, and LLVM testing support.

## Dependencies
The target depends on LLDB Core, Interpreter, ObjectFileELF plugin, PlatformLinux plugin, SymbolFileSymtab plugin, Symbol, Target, Utility, UtilityHelpers, and LLVMTestingSupport.

## Integration points
This file is the build entry point for data formatter unit tests. Changes to formatter tests, plugin use, or formatter dependencies often require updates here.

## Risks
Missing libraries can produce link failures that are not obvious from individual test sources. Adding a new test source without listing it here leaves it outside normal unit-test coverage.

## Test/build signals
A successful `LLDBFormatterTests` build signals that formatter tests have the required LLDB components. Link failures identify dependency drift; missing source entries mean coverage gaps rather than runtime failures.
