# Research: sources/llvm-project/clang/test/CodeGen/sanitize-address-field-padding.cpp

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-address-field-padding.cpp`
Purpose: extensive ASan field-padding policy test covering which C++ classes get intra-object redzones, which are excluded, and how constructors/destructors/operator= change. Important symbols are `Positive1`, `ClassWithVirtualBase`, `WithFlexibleArray*`, `Negative1`-`Negative5`, ignorelisted types, `InheritsFrom_WithVirtualDtor`, and `MakeTrivialCopy`; configuration includes ignorelist files and `-fsanitize-address-field-padding=1`. Dependencies are ASan, ignorelist handling, constructor aliases, and IR layout checks; integration role is to pin both data layout rewriting and poisoning/unpoisoning hooks. Risk/study notes: this area is high-risk because padding affects ABI/layout, destructor emission, and copy semantics; the file explicitly guards against unwanted memcpy lowering and ctor-alias optimization.
