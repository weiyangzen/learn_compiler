# Research: sources/llvm-project/clang/include/clang/Sema/ParsedAttr.h

Source group: `group-004810-e96ed7debe46`
Grouped report: `Docs/researches/groups/group-004810-e96ed7debe46_research.md`

## `sources/llvm-project/clang/include/clang/Sema/ParsedAttr.h`
Purpose: parsed-attribute storage layer for Sema, including attribute arguments, special-case payloads, allocation pools, and attribute list manipulation.

- Important symbols: `ParsedAttr`, `AvailabilityChange`, `ArgsUnion`, `AttributeFactory`, `AttributePool`, `ParsedAttributesView`, `ParsedAttributes`, and enums `AttributeArgumentNType` / `AttributeDeclKind`.
- Configuration/encoding details: `ParsedAttr` inherits `AttributeCommonInfo` and uses `llvm::TrailingObjects` to inline heterogeneous payloads: argument unions, availability data, type-tag data, parsed type payload, and property payload. Several booleans cache semantic state such as `Invalid`, `UsedAsTypeAttr`, `HasProcessingCache`, and `IsPragmaClangAttribute`.
- Dependencies: attribute metadata (`ParsedAttrInfo`, `AttrSubjectMatchRules`, `AttributeCommonInfo`), parser ownership types (`ParsedType`), source locations, diagnostics, and LLVM allocator/container utilities.
- Integration role: parser populates `ParsedAttributes`; later Sema queries arity, appertains-to rules, language/target availability, semantic spelling, OpenCL/SYCL/HLSL address-space mapping, and delayed-argument handling. `AttributeFactory`/`AttributePool` amortize many short-lived allocations during parsing.
- Risks: object lifetime is custom and nonstandard (`~ParsedAttr()` and `operator delete` deleted); trailing-object exclusivity rules must stay consistent with constructors and `allocated_size`; cached processing state is mutable and can become stale if invariants change.
- Study notes: focus on constructor variants and pool `create*` methods first, then on query helpers like `checkExactlyNumArgs`, `diagnoseAppertainsTo`, and `asOpenCLLangAS` to see how syntax storage feeds semantic validation.
