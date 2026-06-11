# Research: sources/llvm-project/clang/test/Analysis/pointer-to-member.cpp

Source group: `group-005044-1ff6b4d1005e`
Grouped report: `Docs/researches/groups/group-005044-1ff6b4d1005e_research.md`

## `sources/llvm-project/clang/test/Analysis/pointer-to-member.cpp`
- Purpose: regression suite for C++ pointer-to-member data/function modeling in the analyzer.
- Important symbols/configuration: `clang_analyzer_eval` drives expected symbolic truth values; core types include `A::MemberPointer`, `A::MemberFnPointer`, numerous namespaces for bug regressions and inheritance-layout cases.
- Dependencies: `core,debug.ExprInspection`; relies on correct C++ semantic handling of `.*`, `->*`, static casts between member-pointer types, virtual dispatch, anonymous members, and diamond inheritance.
- Integration role: protects analyzer reasoning for truthiness, equality, dereference validity, casts across inheritance hierarchies, and member access through complex layouts.
- Risks: inheritance conversion cases (`testPointerToMemberMiscCasts2`, `testPointerToMemberDiamond`, `testStaticCasting`) are ABI-sensitive conceptually, even though this test only asserts analyzer semantics, not codegen. `testDereferencing` checks UB on null member-pointer dereference explicitly.
- Study notes: `PR15742` and `D126198` are no-crash regressions; many sections validate that symbolic member-pointer adjustments preserve distinct offsets rather than collapsing aliases.
