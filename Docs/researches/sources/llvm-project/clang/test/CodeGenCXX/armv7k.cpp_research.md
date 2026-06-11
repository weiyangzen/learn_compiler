# Research: sources/llvm-project/clang/test/CodeGenCXX/armv7k.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/armv7k.cpp`
- Purpose: WatchOS/arm64_32 ABI regression mirroring some arm64 behavior: 64-bit guard vars, RTTI visibility handling, and varargs type details.
- Key points: local static `A a` checks guard acquire signature; `test1`/`test2` cover POD size and hidden RTTI forms; `whatsVaList(__builtin_va_list)` verifies the lowered type is based on `char*`. Study note: this file spans two related Apple watch ABIs and focuses on frontend IR conventions.
