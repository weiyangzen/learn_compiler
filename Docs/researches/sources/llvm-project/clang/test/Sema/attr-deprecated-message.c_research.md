# Research: sources/llvm-project/clang/test/Sema/attr-deprecated-message.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-deprecated-message.c`
Purpose: GNU `deprecated("message")` message propagation test across typedefs, functions, enums, and variables. Important symbols are `INT1/INT2`, `f1/f2`, `Color`, and `g2`, each chosen to show the message appears at use sites. Integration role: ensures deprecation text survives aliasing and redeclaration layers. Study note: `typedef INT1 INT1a;` intentionally warns because the source typedef itself is deprecated.
