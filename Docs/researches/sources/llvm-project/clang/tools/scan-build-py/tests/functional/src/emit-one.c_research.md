# Research: sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/emit-one.c

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/emit-one.c`
Positive analyzer fixture meant to emit a bug under assertion/division flow: `div_test` loops from `i = 0`, so `div(0, 0)` is reachable. It also contains dead-simple extra code in `do_nothing`. Integration role is analyzer detection coverage, especially around assertion-enabled paths and integer divide-by-zero.
