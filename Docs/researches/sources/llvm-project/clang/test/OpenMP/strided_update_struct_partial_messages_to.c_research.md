# Research: sources/llvm-project/clang/test/OpenMP/strided_update_struct_partial_messages_to.c

Source group: `group-005917-82085aeab671`
Grouped report: `Docs/researches/groups/group-005917-82085aeab671_research.md`

## `sources/llvm-project/clang/test/OpenMP/strided_update_struct_partial_messages_to.c`
Purpose: same partial sparse acceptance for `to(...)` on struct members. Important symbols/config: `s.data`, large stride, runtime-dependent `offset-1`. Dependencies: same semantic acceptance envelope for `to`. Integration role: keeps sparse struct-member transfers aligned across directions. Risks/study notes: another policy regression test rather than a pure parser test.
