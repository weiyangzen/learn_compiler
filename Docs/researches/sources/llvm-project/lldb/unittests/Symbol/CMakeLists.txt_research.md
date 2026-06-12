# Research: sources/llvm-project/lldb/unittests/Symbol/CMakeLists.txt

## Purpose
This CMake file defines the broad LLDB symbol unit test target and registers its YAML input fixture.

## Important APIs/Data Structures
`add_lldb_unittest(SymbolTests ...)` includes the listed symbol-related test sources, including the files in this work item and additional sibling tests. Link libraries include `lldbCore`, `lldbHost`, `lldbSymbol`, `lldbUtilityHelpers`, object-file plugins, DWARF/symtab symbol file plugins, Clang type system plugin, SymStore locator plugin, and `LLVMTestingSupport`. `test_inputs` registers `inlined-functions.yaml`.

## Control Flow
CMake builds one `SymbolTests` executable from all symbol unit test sources, links the required product plugins/libraries, and makes the YAML input available to tests.

## Dependencies
Dependencies span LLDB core, host, symbol, object file, symbol file, type system, symbol locator, and test helper libraries.

## Integration Points
This target is the integration point for symbol serialization, line tables, symbol lookup, mangling, postfix expressions, SymStore parsing, and related symbol tests.

## Risks
Because many unrelated symbol tests share one executable, plugin initialization and link dependencies can affect tests outside the source being edited. Missing input registration would break tests that consume `inlined-functions.yaml`.

## Test/Build Signals
Successful build signals that all symbol test sources and plugins link together; passing `SymbolTests` validates the combined symbol subsystem scenarios.
