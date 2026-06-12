# Research: sources/llvm-project/lldb/source/Symbol/CMakeLists.txt

## Purpose
This CMake file builds LLDB's central `lldbSymbol` library. It aggregates symbol, type, unwind, object-file, variable, and symbol-context implementation files.

## Important APIs and Data Structures
The target is `lldbSymbol`, declared with `add_lldb_library(... NO_PLUGIN_DEPENDENCIES ...)`. Listed sources include `ArmUnwindInfo.cpp`, `Block.cpp`, `UnwindPlan.cpp`, `Function.cpp`, `SymbolFile.cpp`, `Type.cpp`, `Variable.cpp`, and many related symbol-layer files. `ADDITIONAL_HEADER_DIRS` points to `${LLDB_INCLUDE_DIR}/lldb/Symbol`.

## Control Flow
CMake compiles all listed symbol sources into one non-plugin library, links LLVM `Support`, and links LLDB libraries needed by symbol-layer code.

## Dependencies
The target links `lldbCore`, `lldbExpression`, `lldbHost`, `lldbTarget`, `lldbUtility`, and `lldbValueObject`, plus LLVM `Support`. It must avoid plugin dependencies because it is a foundational library.

## Integration Points
`lldbSymbol` is consumed by unwind plugins, target/process code, expression/type code, object and symbol file implementations, and value-object layers. In this work item, it is the build home for `ArmUnwindInfo.cpp` and `Block.cpp`.

## Risks
Because the target is foundational and non-plugin, adding sources with plugin-level dependencies can create layering or link cycles. Removing a source can break broad symbol functionality even if the CMake configure step succeeds.

## Test/Build Signals
Build signals include successful construction of `lldbSymbol` and all downstream libraries that link it. Functional signals include symbol context lookup, function/block range handling, type and variable parsing, unwind-plan generation, object-file symbol tables, and expression/value-object integration.
