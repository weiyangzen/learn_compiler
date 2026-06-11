# Research: sources/libabigail/tests/data/test-diff-filter/test44-anonymous-data-member-v1.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test44-anonymous-data-member-v1.c`
Variant adds `char e` to both anonymous aggregates. Risk: field addition occurs inside flattened anonymous-member namespaces, which can complicate diff paths.
