# Research: sources/llvm-project/clang/test/Driver/darwin-ld-lto-lld.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-ld-lto-lld.c`
Purpose: checks Darwin+l ld LTO object-path plumbing. Important flags are `-flto=full/thin` and emitted `-object_path_lto` names (`cc-*` vs `thinlto-*`). Role: linker temp-file contract for lld. Risk: filename conventions and LTO mode branching are brittle.
