# Research: sources/llvm-project/clang/test/Driver/fsanitize-memtag.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-memtag.c`
Tests MemTag sanitizer constraints: incompatible combinations with ASan/HWASan, AArch64-only support, requirement for MTE hardware support (`+mte` / `armv8-a+memtag`), sanitizer expansion to `memtag-stack,memtag-heap,memtag-globals`, and rejection of `-fsanitize-trap=memtag`. The file is ABI/hardware-feature relevant because the driver must enforce architecture feature availability.
