# Research: sources/llvm-project/clang/test/SemaTemplate/copy-ctor-assign.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/copy-ctor-assign.cpp`
Purpose: verifies implicit copy constructor / assignment generation still works correctly when templated converting constructors or assignments are present.

- Configuration: simple `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `X<T>` with templated copy/assignment from `X<U>`, `X1`/`X2`/`X3` inheritance case.
- Dependencies: semantic special-member synthesis and overload selection.
- Integration role: ensures the compiler prefers synthesized same-type copy/assign when templated conversions would be ill-formed, and that base assignment operators remain visible enough for derived assignment.
- Risks: errors are intentionally triggered in templated bodies (`other.value + 1`) only when conversion from mismatched `U` is selected; accidental eager instantiation would break valid cases.
- Study notes: `test2` / `test3` are the negative instantiation points; `test_X2` checks assignment operator inheritance and hiding.
