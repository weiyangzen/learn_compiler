# Research: sources/llvm-project/clang/unittests/ASTMatchers/CMakeLists.txt

Source group: `group-006110-5a8b5a26b40d`
Grouped report: `Docs/researches/groups/group-006110-5a8b5a26b40d_research.md`

## `sources/llvm-project/clang/unittests/ASTMatchers/CMakeLists.txt`
Purpose: defines the `ASTMatchersTests` unit test target for the non-dynamic AST matcher test suite.

Important symbols/configuration:
- `add_clang_unittest(ASTMatchersTests ...)` builds a single test binary from:
  - `ASTMatchersInternalTest.cpp`
  - `ASTMatchersNodeTest.cpp`
  - `ASTMatchersNarrowingTest.cpp`
  - `ASTMatchersTraversalTest.cpp`
- `CLANG_LIBS` links matcher-facing Clang libraries: `clangAST`, `clangASTMatchers`, `clangBasic`, `clangFrontend`, `clangSerialization`, `clangTooling`.
- `LINK_LIBS` adds test support libraries: `clangTesting`, `LLVMTestingSupport`.
- `LLVM_COMPONENTS` requests `FrontendOpenMP`, `Support`, `TargetParser`.
- `add_subdirectory(Dynamic)` splits dynamic matcher tests into a separate nested target.

Dependencies:
- CMake’s LLVM/Clang test macros and the listed Clang/LLVM libraries.
- The explicit `TargetParser` component aligns with the traversal test file including target/host parser headers.

Integration role:
- This is the build entry point wiring the AST matcher unit sources into Clang’s test infrastructure.
- It defines the static matcher test boundary and delegates dynamic matcher coverage to the `Dynamic` subdirectory.

Risks:
- Library/component drift is the main maintenance risk; adding tests that use new subsystems may require updating `CLANG_LIBS` or `LLVM_COMPONENTS`.
- Splitting static and dynamic matcher tests across two targets can hide missing link dependencies if code migrates between directories.

Study notes:
- Useful for understanding which matcher tests are grouped together and which runtime facilities the suite assumes.
- The presence of `clangTesting`/`LLVMTestingSupport` signals that many helper utilities come from shared test infrastructure rather than the individual `.cpp` files.
