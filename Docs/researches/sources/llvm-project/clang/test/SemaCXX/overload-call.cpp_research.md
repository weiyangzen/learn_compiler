# Research: sources/llvm-project/clang/test/SemaCXX/overload-call.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/overload-call.cpp`
Large baseline overload-resolution suite covering arithmetic promotions, varargs, string literals, enums, qualifiers, derived-to-base, references, incomplete types, ADL, deleted functions, ambiguous callable objects, and candidate-note wording. It is effectively a semantic survey for ordinary function-call overload resolution. Risk is broad because many unrelated ranking rules are encoded in one file.
