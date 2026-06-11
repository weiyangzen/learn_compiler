# Research: sources/libabigail/tests/data/test-diff-suppr/test23-alias-filter-v0.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test23-alias-filter-v0.c`
Baseline alias/versioned-symbol suppression test. `struct S { int m0; }`, implementation `__private_function(S*)`, two public aliases `function1`/`function2`, and `.symver` mappings create versioned alias symbols. Integration role: ensure changes behind aliased/private implementations can be filtered appropriately.
