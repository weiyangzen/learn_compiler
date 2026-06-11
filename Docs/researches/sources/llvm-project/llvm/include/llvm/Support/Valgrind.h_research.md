# Research: sources/llvm-project/llvm/include/llvm/Support/Valgrind.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Valgrind.h`
Purpose: declares optional integration points for Valgrind. Important symbols are `sys::RunningOnValgrind()` and `sys::ValgrindDiscardTranslations(const void*, size_t)`. Dependency surface is minimal: `Compiler.h` and `<cstddef>`. Integration role: lets JIT/self-modifying code detect Valgrind and invalidate translated code ranges. Risks/study notes: header promises APIs are no-ops unless LLVM was built with Valgrind support and is actually running under it.
