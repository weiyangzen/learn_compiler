# Research: sources/libabigail/tests/data/test-abicompat/test8-fn-changed-libapp-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test8-fn-changed-libapp-v1.c`
New provider implementation now reads `m0 + m1` from a grown struct. Integration role is to make the extra field semantically observable, not just structurally present. Risk: old callers may pass a smaller object than the new callee expects.
