# Research: sources/llvm-project/clang/test/AST/ast-dump-sme-attributes.cpp

Source group: `group-005028-71404d51c3e4`
Grouped report: `Docs/researches/groups/group-005028-71404d51c3e4_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-sme-attributes.cpp`
- Purpose: AST dump coverage for AArch64 SME-related function type qualifiers and attributes in C++20, including methods, lambdas, typedef’d function pointers, and PCH serialization.
- Important symbols/config: `Foo` methods `f_streaming`, `f_streaming_compatible`, `f_locally_streaming`, `f_shared_za`, `f_new_za`, `f_preserves_za`, `test_lambda`, `s_ptrty`, `test_streaming_ptrty`; `RUN` enables `-target-feature +sme`.
- Dependencies: AArch64 SME front-end support, attribute parsing (`__arm_streaming`, `__arm_inout("za")`, `__arm_new("za")`, etc.), lambda lowering, function-type printing, PCH round-trip.
- Integration role: verifies SME qualifiers appear both in method signatures and as attached AST attrs, and that these qualifiers propagate into lambda call operators/conversion operators and pointer typedefs.
- Risks: highly coupled to function-type pretty-printing; SME attribute spelling or calling-convention text changes can invalidate many checks.
- Study notes: the lambda block is the richest part: it shows how SME qualifiers affect synthesized `operator()`, conversion operator, and `__invoke`.
