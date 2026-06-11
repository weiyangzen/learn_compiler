# Research: sources/libabigail/tests/data/test-read-ctf/test-forward-undefine-type-decl.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-forward-undefine-type-decl.c`
Purpose: undefined forward-declaration fixture. `struct key_type` and `union key_utype` are never defined, but are referenced in callback typedef `key_restrict_link_func_t` and `struct key_restriction`; the reader must preserve incomplete types without inventing bodies.
