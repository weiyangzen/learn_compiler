# Research: sources/llvm-project/clang-tools-extra/modularize/CMakeLists.txt

## Purpose
This CMake file defines the `modularize` Clang extra tool target, its source files, generated-option dependency, linked libraries, and install rule.

## Important APIs/data structures
The build uses `set(LLVM_LINK_COMPONENTS ...)`, `add_clang_tool(modularize ...)`, `clang_target_link_libraries`, and `install(TARGETS ...)`. Source files include `Modularize.cpp`, `ModuleAssistant.cpp`, `ModularizeUtilities.cpp`, `CoverageChecker.cpp`, and `PreprocessorTracker.cpp`.

## Control flow
CMake declares required LLVM components (`Option`, `Support`, `TargetParser`), creates the `modularize` executable, adds a dependency on `ClangDriverOptions`, links Clang frontend/tooling libraries, and installs the runtime into the Clang extras component.

## Dependencies
The target links against Clang AST, Basic, Driver, Options, Frontend, Lex, Serialization, and Tooling libraries. It also depends on LLVM option/support/target-parser components for command-line parsing, file/path utilities, and target defaults.

## Integration points
This is the build integration point for modularize's CLI, module-map assistant, module-map coverage checker, utility loader, and preprocessor tracker. `ClangDriverOptions` ensures driver option tables are available to code that parses frontend arguments.

## Risks
The source list includes `PreprocessorTracker.cpp`, which is not part of this research item but is required by `Modularize.cpp`. Removing or changing any linked Clang libraries can break AST traversal, module map parsing, preprocessing, or `ClangTool` execution.

## Test/build signals
Successful build produces the `modularize` executable. Installation places the runtime in `${CMAKE_INSTALL_BINDIR}` under the `clang-extras` component.
