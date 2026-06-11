# Research: sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v2.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-allow-type-region-v2.c`
Variant inserts `incorrectly_inserted` before `m1`, then keeps reserved slots starting at `reserved2`. This violates the intended reserved-region policy because the insertion is not confined to reserved space. Risk: total type size alone is not a sufficient compatibility signal.
