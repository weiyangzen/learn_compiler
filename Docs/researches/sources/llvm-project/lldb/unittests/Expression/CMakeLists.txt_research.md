# Research: sources/llvm-project/lldb/unittests/Expression/CMakeLists.txt

## Purpose
This CMake file defines the `ExpressionTests` LLDB unit-test target and its optional AArch64-specific linkage.

## Important APIs/Data Structures
The file conditionally sets `LINK_COMPONENTS_AARCH` and `LINK_LIBS_AARCH` when `AArch64` is present in `LLVM_TARGETS_TO_BUILD`. `add_lldb_unittest(ExpressionTests ...)` lists all expression test sources and links required LLDB plugins, helpers, and LLVM components.

## Control Flow
CMake first detects AArch64 target availability. It then creates `ExpressionTests` with Clang parser/decl-map tests, diagnostics, DWARF expression tests, C++ module configuration tests, expression-label tests, IR memory-map tests, and `ValueMatcher.cpp`. If AArch64 is available, it also defines `ARCH_AARCH64` for the target.

## Dependencies
The target links LLVM `Support` and optional `AArch64`; LLDB libraries include core, ELF and Wasm object plugins, Wasm symbol vendor, Linux platform, Clang expression parser, Clang type system, utility libraries, symbol helpers, and `LLVMTestingSupport`.

## Integration Points
This target brings together expression parser, DWARF expression evaluator, target/platform, object-file, symbol, and test-helper infrastructure. The compile definition controls additional AArch64 ABI tests inside `DWARFExpressionTest.cpp`.

## Risks
The test target has broad plugin dependencies, so missing plugin linkage can appear as runtime initialization or symbol-file failures. AArch64-specific coverage is conditional and absent from non-AArch64 LLVM target builds.

## Test/Build Signals
Successful build indicates expression unit tests can link against Clang, DWARF, Wasm, platform, and helper components. Runtime pass/fail gives coverage over expression metadata, parsing configuration, diagnostics, memory allocation policy, and DWARF expression evaluation.
