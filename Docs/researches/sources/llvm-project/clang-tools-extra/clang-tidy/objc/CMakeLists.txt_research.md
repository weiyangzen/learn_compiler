# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/CMakeLists.txt

## Purpose
Builds the Objective-C clang-tidy module static library.

## Important APIs/Data Structures
Defines `clangTidyObjCModule` with all ObjC check sources, link libraries, generated dependencies, and private clang target libraries.

## Control Flow
CMake lists source files, links against `clangTidy` and `clangTidyUtils`, depends on generated driver/OpenMP artifacts, and links AST/basic/lex libraries.

## Dependencies
Depends on LLVM Support/FrontendOpenMP and clang libraries used by ObjC checks.

## Integration Points
Integration point for building and linking the ObjC module so `ObjCTidyModule.cpp` registration is available.

## Risks
Missing a new check source or required clang library here would compile-fail or silently omit registration.

## Test/Build Signals
Build signal is successful `clangTidyObjCModule` target build; tests require this target linked into clang-tidy.

## Additional scope note
For this directory, the source list and link libraries are the source of truth for whether the module can be built independently and whether its registered checks have all required clang components available.
