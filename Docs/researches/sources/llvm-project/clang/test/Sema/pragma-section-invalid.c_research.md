# Research: sources/llvm-project/clang/test/Sema/pragma-section-invalid.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-section-invalid.c`
Mach-O-target validation for MS-style `#pragma data_seg` under `-fms-extensions`. It rejects a plain section name lacking `segment,section` while accepting a valid Mach-O pair. Integration point is section attribute target validation shared with pragma lowering.
