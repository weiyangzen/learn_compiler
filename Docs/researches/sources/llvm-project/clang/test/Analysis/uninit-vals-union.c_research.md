# Research: sources/llvm-project/clang/test/Analysis/uninit-vals-union.c

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/uninit-vals-union.c`
- `Purpose:` No-crash coverage for union memory treated through an incompatible pointer cast.
- `Key symbols/config:` `U` is a union with `int y`; it is cast to `A *` and dereferenced after a compile-time incompatible-pointer-types warning.
- `Dependencies/integration:` Runs under `core.builtin`.
- `Risks/study notes:` The analyzer should tolerate the bad cast and not crash even though C typing is already invalid.
