# Research: sources/llvm-project/flang/unittests/Frontend/CMakeLists.txt

## Purpose
This CMake file builds the GoogleTest suite for Flang frontend unit tests. It groups action, compiler-instance, and code-generation action tests into one executable.

## Important APIs/Data Structures
- `set(LLVM_LINK_COMPONENTS ...)` requests LLVM target, target parser, and core components.
- `add_flang_unittest(FlangFrontendTests ...)` declares the test executable and source list.
- `target_link_libraries()` links Flang frontend, frontend tool, lowering, parser, semantics, support, and evaluate libraries.
- `clang_target_link_libraries()` and `mlir_target_link_libraries()` add Clang Basic and MLIR IR dependencies.

## Control Flow
CMake sets LLVM components, registers the three frontend test sources, and then attaches Flang, Clang, and MLIR library dependencies. There are no conditions in this file.

## Dependencies
The build depends on Flang frontend/tool libraries, Fortran parser/semantics/evaluate/support libraries, Clang Basic, MLIR IR, and LLVM target infrastructure.

## Integration Points
The resulting `FlangFrontendTests` target participates in the Flang unit-test suite and validates frontend APIs used by `flang-new` style driver flows.

## Risks
Frontend tests often create temporary files and initialize targets; missing target components or library dependencies show up as link failures or runtime action failures. Adding new frontend tests may require expanding the library list.

## Test/Build Signals
Successful configuration and linking of `FlangFrontendTests` confirms that frontend unit tests have the required parser, semantics, lowering, LLVM, Clang, and MLIR components available.
