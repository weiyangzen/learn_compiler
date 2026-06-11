# Research: sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-member-func-cast.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-member-func-cast.cpp`
Purpose: tests method-pointer casts, boolean conversion, reinterpretation, and base/derived adjustment for two-target ABIs. Important symbols are PMF anonymous-record lowering, target-specific x86 vs AArch64 rules, `member_ptr_to_bool`, reinterpret bitcopy, and adjustment-field updates for `Base1`/`Base2`/`Derived`. Integration role: this validates CIR’s ABI-aware PMF lowering against OGCG across both major Itanium-style PMF layouts. Risks/study notes: AArch64 uses tag bits in the adjustment field while x86 uses the function-pointer field; mixing those rules is a high-risk regression point.
