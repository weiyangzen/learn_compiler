# Research: sources/llvm-project/clang/test/SemaTemplate/dependent-names-no-std.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/dependent-names-no-std.cpp`
Purpose: verifies dependent-name diagnostics remain correct even when `std` is absent.

- Configuration: `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `PR10053::A`, `ns::Data`, unqualified call `f(t)`.
- Dependencies: two-phase lookup and ADL diagnostics.
- Integration role: ensures Clang reports the classic “neither visible in template definition nor found by ADL” message without relying on incidental `std` contents.
- Risks: intentionally minimal environment; diagnostic quality is the target.
- Study notes: `A<ns::Data>` instantiation demonstrates ADL failure despite a later `f(ns::Data)` declaration in the surrounding namespace.
