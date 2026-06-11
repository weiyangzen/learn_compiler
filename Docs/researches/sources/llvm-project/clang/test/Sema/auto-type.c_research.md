# Research: sources/llvm-project/clang/test/Sema/auto-type.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/auto-type.c`
Purpose: comprehensive `__auto_type` semantics test in C11 mode. Important cases include extension warnings, self-reference (`e`), forbidden positions (struct member, function return, K&R parameter), multi-declarator type mismatch (`f/g`), bit-field initializer rejection, qualifier propagation/`_Atomic` behavior, `_Generic` interactions, and invalid array/initializer-list uses. Integration role: defines GNU-style deduced-type behavior in C Sema; risk/study note: several assertions pin canonical type formation, not just diagnosis presence.
