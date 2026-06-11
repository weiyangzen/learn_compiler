# Research: sources/llvm-project/clang/test/Sema/pragma-pack-apple.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-pack-apple.c`
Small driver-level behavior test for `-fapple-pragma-pack`. `#pragma pack(show)` differs after `push`/`pack(2)`/`pack()` depending on Apple compatibility mode: default shows `8`, Apple mode shows `1`. This isolates a vendor-compatibility switch.
