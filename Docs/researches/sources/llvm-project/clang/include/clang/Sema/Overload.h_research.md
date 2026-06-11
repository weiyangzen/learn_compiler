# Research: sources/llvm-project/clang/include/clang/Sema/Overload.h

Source group: `group-004810-e96ed7debe46`
Grouped report: `Docs/researches/groups/group-004810-e96ed7debe46_research.md`

## `sources/llvm-project/clang/include/clang/Sema/Overload.h`
Purpose: central Sema-side model for C++ overload resolution, implicit conversion ranking, overload candidate storage, and deferred template candidate handling.

- Important symbols: `OverloadingResult`, `ImplicitConversionKind`, `ImplicitConversionRank`, `NarrowingKind`, `StandardConversionSequence`, `UserDefinedConversionSequence`, `ImplicitConversionSequence`, `OverloadCandidate`, `OverloadCandidateSet`, and `isBetterOverloadCandidate`.
- Configuration/encoding details: many enums are intentionally rank-ordered so smaller values mean “better”; `OverloadCandidateRewriteKind` is both bitflag and preference rank; several structs use bitfields and opaque `QualType` pointers for size/perf; `OverloadCandidateSet` has inline storage plus `BumpPtrAllocator` fallback.
- Dependencies: tightly coupled to AST decl/type/expr nodes, template deduction (`TemplateDeduction.h`), diagnostics/fix-its, `Sema`, LLVM containers/allocator utilities, and language-mode concepts like CUDA, OpenCL, HLSL, Objective-C ARC, and C++20 operator rewriting.
- Integration role: this header is effectively the semantic contract between overload-building code and overload-comparison/diagnostic code. It models viable/bad/ambiguous conversions, tracks final conversion for conversion operators, and supports deferred template deduction for code completion and performance-sensitive paths.
- Risks: union + manual lifetime management (`ImplicitConversionSequence`, `AmbiguousConversionSequence`) is correctness-sensitive; bitfield packing and opaque-pointer storage make invariant violations hard to debug; deferred candidate intrusive list and inline allocator require matching destruction logic; many language-specific conversion kinds increase risk of comparator/regression bugs.
- Study notes: start with `StandardConversionSequence::isPerfect`, `ImplicitConversionSequence::getKindRank`, `OverloadCandidate::isPerfectMatch`, `OverloadCandidateSet::BestViableFunction`, and `OperatorRewriteInfo`; these show how ranking, rewritten operators, and deferred candidates fit together.
