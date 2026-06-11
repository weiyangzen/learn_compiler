# Research: sources/llvm-project/clang/test/Index/overrides.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/overrides.cpp`
Purpose: test libclang’s override tracking for virtual methods, including multiple base subobjects and out-of-line definitions. The class graph is small but chosen to create one override of `g` and one method `D::f` overriding both `A::f` and `B::f`.

Important symbols/configuration: `A::f`, `B::f`, `B::g`, `C : B, A`, `D : C`, pure virtual `E::h`, and template member `E::i`. Dependencies are C++ virtual dispatch semantics and `c-index-test`; integration role is emitting `[Overrides @...]` metadata on method cursors. Risk is low but the multiple-inheritance case is exactly where override reporting can regress.

Study notes: the file also checks that a function template member is indexed as `FunctionTemplate`, separate from virtual-method handling.
