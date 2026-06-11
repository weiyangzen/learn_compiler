# Research: sources/llvm-project/clang/test/Driver/memtag.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/memtag.c`
Purpose: non-Android memtag sanitizer driver test for GNU/Linux AArch64, parallel to the Android file but without the Android memtag note. It verifies cc1 sanitizer sets, linker `-z memtag-mode=*`, `-z memtag-heap`, `-z memtag-stack`, and invalid mode handling. Integration role: documents the generic ELF memtag contract. Study note: disable-order handling is explicitly tested with `-fno-sanitize=memtag`.
