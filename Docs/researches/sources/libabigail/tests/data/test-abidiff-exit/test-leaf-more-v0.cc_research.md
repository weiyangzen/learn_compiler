# Research: sources/libabigail/tests/data/test-abidiff-exit/test-leaf-more-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-more-v0.cc`
Baseline leaf-change fixture exporting deleted/changed vars and functions plus a pointer to a `changed` struct. It provides old-side state for mixed direct and indirect ABI changes. Study note: `indirectly_changed_*` are meant to test whether dependent-type changes are handled distinctly from local signature/type changes.
