# Research: sources/llvm-project/clang/test/SemaCXX/member-expr.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/member-expr.cpp`
- `Purpose / integration`: Large member-expression diagnostic suite covering `.`, `->`, overloaded function bases, static vs non-static members, dependent template member syntax, typo recovery, and pointer-vs-object fixits.
- `Key points`: Early cases reject referring to nested type `E` via member access; later namespaces cover mistaken function/member references, `template` keyword misuse, overloaded function sets in member expressions, pointer-vs-object fixits (`PR15045`), and malformed dependent template lookup. This is a primary diagnostic-quality file for `MemberExpr`.
