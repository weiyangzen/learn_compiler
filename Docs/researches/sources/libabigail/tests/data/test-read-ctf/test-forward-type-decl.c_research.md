# Research: sources/libabigail/tests/data/test-read-ctf/test-forward-type-decl.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-forward-type-decl.c`
Purpose: forward-declaration and circular-reference fixture. `page_t`, `struct rb_node`, `struct page`, and `struct address_space` reference one another through pointers; global `addr` keeps the graph reachable.
