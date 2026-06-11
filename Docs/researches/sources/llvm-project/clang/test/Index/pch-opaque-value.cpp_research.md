# Research: sources/llvm-project/clang/test/Index/pch-opaque-value.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/pch-opaque-value.cpp`
Purpose: verify that libclang can produce a stable USR/extent for an opaque value introduced by a catch-by-value exception variable when loaded from PCH. The source is minimal around `catch (S e)`.

Important symbols/configuration: `struct S` with constructors/destructor, `void f()` containing `catch (S e)`, `c-index-test -write-pch`, and `-test-load-tu-usrs`. Dependencies are C++ exception AST serialization and USR generation. Risk is narrow but subtle: exception variables can be represented differently from ordinary parameters/locals.

Study notes: the `CHECK` key `c:pch-opaque-value.cpp@86@F@f#@e` is specifically guarding the catch variable’s serialized identity.
