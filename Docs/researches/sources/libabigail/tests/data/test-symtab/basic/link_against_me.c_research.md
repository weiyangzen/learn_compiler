# Research: sources/libabigail/tests/data/test-symtab/basic/link_against_me.c

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-symtab/basic/link_against_me.c`
Defines `undefined_variable` and `undefined_function`, despite the names, to be linked into other test DSOs. Its role is to create imported references in dependent test libraries when they call or access these symbols. Risk is name confusion during debugging because the definitions live here while other files treat them as externals.
