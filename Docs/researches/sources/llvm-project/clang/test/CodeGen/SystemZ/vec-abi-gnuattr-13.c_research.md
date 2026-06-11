# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-13.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-13.c`
- Purpose: positive test that even static-to-static varargs vector passing can expose ABI, because the `va_list` may escape onward.
- Important symbols/config: `static int bar(int N, ...);`, local `foo()` passes vector, exported `fun()` calls `foo()`.
- Dependencies/integration: contrasts with `03`; direct static vector calls are safe, but static varargs vector use is treated conservatively as ABI-visible.
- Risks/study notes: this codifies a conservative rule around `va_list` propagation. It is an important semantic exception.
