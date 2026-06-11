# Research: sources/llvm-project/clang/include/clang/Basic/TargetCXXABI.h

Source group: `group-004794-86250128c0b8`
Grouped report: `Docs/researches/groups/group-004794-86250128c0b8_research.md`

## `sources/llvm-project/clang/include/clang/Basic/TargetCXXABI.h`
- Purpose: defines `clang::TargetCXXABI`, a cheap value-type wrapper over target C++ ABI choice and ABI policy queries used by semantic analysis, layout, and codegen decisions.
- Important symbols/configuration: `Kind` is generated from `TargetCXXABI.def`; `getABIMap()` and `getSpellingMap()` provide string↔enum canonicalization; policy methods cover relative vtables, supported ABI per `llvm::Triple`, constructor variants, key-function behavior, member-function alignment, argument destruction order, and `TailPaddingUseRules`.
- Dependencies/integration: depends on `llvm::Triple`, `llvm::StringMap`, and `llvm_unreachable`; its queries are consumed by `TargetInfo` and any component needing ABI-specific class layout or thunk/vtable semantics.
- Risks/study notes: `getSpelling()` assumes the `Kind` exists in the map; several policies are hardcoded by ABI kind, so adding a new ABI requires updating every switch or behavior silently becomes unreachable-only.
