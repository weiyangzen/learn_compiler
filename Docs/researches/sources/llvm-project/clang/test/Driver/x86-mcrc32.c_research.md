# Research: sources/llvm-project/clang/test/Driver/x86-mcrc32.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/x86-mcrc32.c`
IR and diagnostic test for `-mcrc32` vs `-msse4.2` interactions. The builtin `__builtin_ia32_crc32qi` requires `+crc32`, and the file shows CRC32 can be enabled independently while contradictory `-mno-crc32` combinations fail. Good study note: Clang models CRC32 as a distinct target feature even though it lives in SSE4.2 ISA space.
