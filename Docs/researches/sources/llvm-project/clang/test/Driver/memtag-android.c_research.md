# Research: sources/llvm-project/clang/test/Driver/memtag-android.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/memtag-android.c`
Purpose: Android-specific memtag sanitizer driver test covering `memtag`, `memtag-stack`, `memtag-heap`, sync/async modes, linker `-z memtag-*` flags, and the Android memtag note. Important checks distinguish cc1 sanitizer sets from linker flags and validate invalid mode rejection. Integration role: ties sanitizer selection to Android linker semantics. Risk: option fan-out is multi-stage and sensitive to disable/override order.
