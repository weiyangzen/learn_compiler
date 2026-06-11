# Research: sources/llvm-project/clang/test/SemaCXX/member-pointer.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/member-pointer.cpp`
- `Purpose / integration`: Comprehensive semantic test for member-pointer formation, conversion, application (`.*`, `->*`), overload sets, access control, template deduction, and malformed declarations.
- `Key points`: Covers invalid member-pointer declarations, derived/base conversions with ambiguity/virtual bases, taking addresses of members/functions, applying pointers to objects/pointers, dependent-template interactions, `bind`-style overload resolution, and many targeted regressions (`PR7176`, `PR9973`, `GH132494`, `deduction1/2`). Study note: this is the primary language-semantics file for pointer-to-member rules.
