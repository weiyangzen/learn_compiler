# Research: sources/llvm-project/clang/include/clang/APINotes/Types.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/APINotes/Types.h`
- Purpose: defines the in-memory schema for Clang API notes metadata, especially Swift/ObjC/C++ interop annotations, nullability, ownership, and enum/tag/typedef decoration.
- Important symbols: `CommonEntityInfo`, `CommonTypeInfo`, `ContextInfo`, `VariableInfo`, `ParamInfo`, `FunctionInfo`, `TagInfo`, `TypedefInfo`, plus enums like `RetainCountConventionKind`, `EnumExtensibilityKind`, `SwiftNewTypeKind`, `SwiftSafetyKind`.
- Data model style: heavily uses bitfields plus `std::optional` and strings; merge behavior is centralized in `operator|=` overloads so overlay/default application order matters.
- Dependencies: `clang/Basic/Specifiers.h` for `NullabilityKind` / `NullabilityKindOrNone`; LLVM `ArrayRef`, `StringRef`, `raw_ostream`.
- Integration role: this is the core header other API-notes readers/writers/mergers must match; `ContextID`, `ContextKind`, `Context`, and `ObjCSelectorRef` are lightweight IDs/references used by higher-level storage/lookup code.
- Visible risks:
  - `CommonTypeInfo::operator|=` uses `if (SwiftConformance) setSwiftConformance(...)`; this looks asymmetric with the other merge rules and may overwrite existing conformance only when already set, rather than when absent.
  - `FunctionInfo::addTypeInfo` asserts `index <= getMaxNullabilityIndex()`, but the payload is a 64-bit bitfield packed in 2-bit slots; allowing the max index may permit a shift at the bit-width boundary.
  - Many getters return `std::optional`; callers must distinguish “unset” from explicit false/none.
- Study notes: pay attention to “audited” flags versus actual values. Several tri-state or optional APIs encode “annotation absent” separately from “annotation explicitly false”.
