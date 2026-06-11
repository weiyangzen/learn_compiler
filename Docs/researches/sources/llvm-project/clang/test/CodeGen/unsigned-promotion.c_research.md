# Research: sources/llvm-project/clang/test/CodeGen/unsigned-promotion.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unsigned-promotion.c`
Purpose: demonstrates that promoted unsigned small types behave differently under signed-vs-unsigned overflow sanitizers. `testshortmul` on `unsigned short` uses signed-overflow checking after promotion to `int`, but unsigned-overflow mode does not use overflow intrinsics here; risk is sanitizing based on source type instead of promoted type.
