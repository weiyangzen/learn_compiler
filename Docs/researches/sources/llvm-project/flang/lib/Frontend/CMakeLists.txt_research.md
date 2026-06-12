# Research: sources/llvm-project/flang/lib/Frontend/CMakeLists.txt

## Purpose

`CMakeLists.txt` defines the `flangFrontend` library target. It enumerates frontend source files, precompiled headers, generated dialect/pass dependencies, linked Flang/MLIR/LLVM/Clang libraries, and LLVM components needed by Flang's frontend driver layer.

## Important APIs and Data Structures

- `get_property(dialect_libs GLOBAL PROPERTY MLIR_DIALECT_LIBS)` and `get_property(extension_libs GLOBAL PROPERTY MLIR_EXTENSION_LIBS)` gather globally registered MLIR dialect and extension libraries.
- `add_flang_library(flangFrontend ...)` creates the frontend library target.
- The source list includes `CompilerInstance.cpp`, `CompilerInvocation.cpp`, `CodeGenOptions.cpp`, parser/frontend action files, frontend options, and text diagnostic implementations.
- Target sections include `PRECOMPILE_HEADERS`, `DEPENDS`, `LINK_LIBS`, `LINK_COMPONENTS`, `MLIR_DEPS`, `MLIR_LIBS`, and `CLANG_LIBS`.

## Control Flow

CMake first captures MLIR dialect and extension library sets, then passes them into `add_flang_library`. Generated dialect/pass targets are listed as explicit dependencies so generated headers exist before compilation. Runtime link inputs are split among Flang libraries, FIR/HLFIR/CUF/MIF dialect and transform libraries, LLVM components, MLIR libraries, and Clang libraries.

## Dependencies

The frontend target depends on Flang parser, semantics, evaluate, support, lower, FIR/HLFIR/CUF/MIF dialects and transforms, OpenACC/OpenMP support, generated pass include targets, LLVM target/frontend components, MLIR conversion/translation libraries, and Clang basic/options libraries.

## Integration Points

This target is the build container for `CompilerInstance`, `CompilerInvocation`, `FrontendAction`, parser actions, codegen/frontend options, and text diagnostics. It links the frontend layer to parser/semantics/evaluate/lowering and to MLIR/LLVM codegen infrastructure used by frontend actions.

## Risks

Missing generated dependencies can cause parallel-build races. Link ordering and duplication matter because the target spans Flang, FIR, MLIR dialects/extensions, LLVM components, and Clang libraries. Precompiled header reuse is disabled, so changes to PCH inputs or source inclusion expectations can affect build time and compatibility. Adding a frontend source without the right link library can surface only on specific build configurations.

## Test and Build Signals

Build signals are successful configuration and compilation of the `flangFrontend` target, especially in clean parallel builds. Link signals include no unresolved references from frontend actions, MLIR/FIR passes, OpenACC/OpenMP support, target handling, or diagnostics. Integration signals include successful `flang` frontend driver tests that parse, lower, emit IR/objects, and print diagnostics.
