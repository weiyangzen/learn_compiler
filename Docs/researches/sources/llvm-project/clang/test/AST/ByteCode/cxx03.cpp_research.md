# Research: sources/llvm-project/clang/test/AST/ByteCode/cxx03.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/cxx03.cpp`
Exercises C++03 constant-evaluation diagnostics under `%clang_cc1 -std=c++03` with and without `-fexperimental-new-constant-interpreter`. Key symbols are `require_constant_initialization`, temporary/subobject member access (`NonLit().value`, `PODType().value`), GNU designated init in `LambdaAccessingADummy`, address-of-temporary checks on `B2().a`, vector-element access `S().w[1]`, and LP64-gated malformed `NullRecord`; integration-wise this is regression coverage for pre-C++11 AST bytecode behavior, with risk concentrated in extension parsing and temporary-lifetime diagnostics.
