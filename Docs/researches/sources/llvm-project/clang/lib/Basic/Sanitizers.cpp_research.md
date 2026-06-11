# Research: sources/llvm-project/clang/lib/Basic/Sanitizers.cpp

Source group: `group-004852-1ea2a62bb738`
Grouped report: `Docs/researches/groups/group-004852-1ea2a62bb738_research.md`

## `sources/llvm-project/clang/lib/Basic/Sanitizers.cpp`
- Purpose: implements parsing, serialization, grouping, hashing, and weighted cutoff handling for sanitizer option sets declared in `Sanitizers.h` / `Sanitizers.def`.
- Important symbols: `SanitizerMaskCutoffs::set`, `operator[]`, `getAllScaled`; `parseSanitizerValue`; `parseSanitizerWeightedValue`; `serializeSanitizerSet`; `serializeSanitizerMaskCutoffs`; `expandSanitizerGroups`; `SanitizerMask::hash_value`; string converters for `llvm::AsanDtorKind` and `llvm::AsanDetectStackUseAfterReturnMode`.
- Configuration/data source: `clang/Basic/Sanitizers.def` is the single source of sanitizer names/groups and drives multiple switch/serialization tables via macros.
- Dependencies: LLVM `StringSwitch`, hashing, formatting, `raw_ostream`; C++ `std::optional`, `std::clamp`, `lround`.
- Integration role: frontend option parsing converts `-fsanitize=` style values into `SanitizerMask`; weighted values populate per-sanitizer cutoffs for later codegen/runtime plumbing.
- Risks: floating-point epsilon handling means values below `1e-9` are treated as absent; weighted parsing accepts only `[0,1]`; `serializeSanitizerMaskCutoffs` trims trailing `0` only, so formatting edge cases depend on `llvm::format("%.8f", ...)`.
- Study notes: group expansion is deliberately unconditional after parse because `AllowGroups` is already applied; the dense macro pattern is typical LLVM tablegen-lite code and worth tracing alongside `Sanitizers.def`.
