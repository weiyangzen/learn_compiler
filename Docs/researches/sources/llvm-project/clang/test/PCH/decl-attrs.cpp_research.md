# Research: sources/llvm-project/clang/test/PCH/decl-attrs.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/decl-attrs.cpp`
Purpose: regression for declaration attributes attached to templates surviving PCH without causing deserialization cycles. Important symbols are `preferred_name::X` with `clang::preferred_name(Y/Z)` and `aligned::X1/X2` using `alignas(Y1*)`/`alignas(Y2*)`; later code checks diagnostics and `alignof`. Dependencies/integration: template attributes referencing aliases of the same template family. Risk/study note: self-referential attribute graphs are the subtle part.
