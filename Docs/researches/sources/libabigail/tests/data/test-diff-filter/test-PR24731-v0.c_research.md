# Research: sources/libabigail/tests/data/test-diff-filter/test-PR24731-v0.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test-PR24731-v0.c`
Union-member-order baseline. `union u` members are `int a; char c; short s;`, and `test_func(union u)` only discards the value. Integration role: compare harmless union declaration reordering.
