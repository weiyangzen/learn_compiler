# Research: sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/Value.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/FlowSensitive/Value.h`
- Purpose: defines abstract interpreted values stored in environments.
- Important symbols/configuration: base `Value` has `Kind` and synthetic string-keyed properties; subclasses are `IntegerValue`, `PointerValue`, and boolean families `TopBoolValue`, `AtomicBoolValue`, `FormulaBoolValue`; `areEquivalentValues` gives a limited semantic equivalence relation.
- Dependencies/integration/risks/study notes: values are arena-owned and identity-based; synthetic properties are disallowed on `RecordValue` because records are modeled via storage/synthetic fields instead; boolean values are tightly tied to `Formula` pointer identity.
