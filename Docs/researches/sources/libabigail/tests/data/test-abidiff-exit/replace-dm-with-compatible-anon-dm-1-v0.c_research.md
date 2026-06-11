# Research: sources/libabigail/tests/data/test-abidiff-exit/replace-dm-with-compatible-anon-dm-1-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/replace-dm-with-compatible-anon-dm-1-v0.c`
Baseline C fixture with `struct user_type { int member; }` and `function(user_type*)`. It serves as the simple pre-kABI form. Risk: later anonymous-union wrapping should be treated as compatible only if member access/layout are preserved.
