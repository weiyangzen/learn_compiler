# Research: sources/llvm-project/clang/test/CodeGen/ms_struct-pack.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_struct-pack.c`
Purpose: checks `#pragma pack` interaction with `__ms_struct__` across large mixed bitfield records. `one_ms`, `two_ms`, `four_ms`, `eight_ms`, and `test0` assert sizes and a detailed dumped bit layout. Integration role is pack-limited MS layout; risk is wrong storage unit alignment under nondefault pack values.
