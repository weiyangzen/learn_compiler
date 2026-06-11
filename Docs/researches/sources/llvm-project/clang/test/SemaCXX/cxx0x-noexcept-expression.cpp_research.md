# Research: sources/llvm-project/clang/test/SemaCXX/cxx0x-noexcept-expression.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx0x-noexcept-expression.cpp`
Purpose: tests `noexcept(expr)` semantics in C++20 mode, including overload references, statement expressions, VLAs, converted constant expressions, `typeid`, and value-dependence. Important symbols: overloaded `f`/`S::g`, `vla(bool b)`, `P1401` narrowing cases, `typeid_::Polymorphic`, and `GH97453::UnconstrainedCtor`. Dependencies are exception-spec evaluation, constant-expression conversion to `bool`, GNU statement expressions, and type-dependent `typeid` behavior. Integration role: protects sema and constant-evaluator logic for computing exception-ness without accidentally evaluating expressions. Risk/study note: VLA cases are explicitly conservative and documented as such; some diagnostics are about extension handling as much as `noexcept`.
