# Research: sources/llvm-project/clang/test/CodeGen/struct-union-BE.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/struct-union-BE.c`
Purpose: ensures `va_arg` of tiny structs/unions on big-endian targets reads the right byte, not a padded high-byte slot. `fstr` and `funi` fetch a one-byte struct/union from `va_list` and abort if the value is not `10`; FileCheck asserts missing GEP offsets that previously skipped bytes. Risk is endian-sensitive ABI bugs in vararg aggregate access.
