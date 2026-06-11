# Research: sources/llvm-project/clang/unittests/ASTMatchers/Dynamic/CMakeLists.txt

Source group: `group-006110-5a8b5a26b40d`
Grouped report: `Docs/researches/groups/group-006110-5a8b5a26b40d_research.md`

## `sources/llvm-project/clang/unittests/ASTMatchers/Dynamic/CMakeLists.txt`
Purpose: defines the separate `DynamicASTMatchersTests` unit test target for runtime-parsed/registry-based AST matcher functionality.

Important symbols/configuration:
- `add_clang_unittest(DynamicASTMatchersTests ...)` builds from:
  - `VariantValueTest.cpp`
  - `ParserTest.cpp`
  - `RegistryTest.cpp`
- Links core matcher libraries plus `clangDynamicASTMatchers`, which is the distinguishing dependency from the parent target.
- Uses `clangTesting` and LLVM components `FrontendOpenMP` and `Support`.

Dependencies:
- Same general Clang AST/matcher/tooling stack as the static matcher tests, but additionally `clangDynamicASTMatchers` for parser/registry/value-layer runtime matcher support.

Integration role:
- Isolates dynamic matcher parsing/registry behavior into its own executable, separate from the compile-time matcher API tests in `ASTMatchersTests`.
- This separation clarifies that dynamic matcher machinery has its own dependency surface and failure domain.

Risks:
- Dynamic matcher tests may lag static matcher feature growth if new matcher APIs are added without corresponding parser/registry exposure.
- Because the target is separate, missing registration/parsing support can pass static tests while still breaking runtime consumers.

Study notes:
- If researching matcher behavior end-to-end, pair this file with the parent `CMakeLists.txt`: static matcher semantics live there, runtime matcher construction/registry semantics live here.
- The absence of `LLVMTestingSupport` here, unlike the parent target, suggests slightly different helper usage in the dynamic test suite.
