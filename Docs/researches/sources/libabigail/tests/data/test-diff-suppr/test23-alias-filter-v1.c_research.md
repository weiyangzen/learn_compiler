# Research: sources/libabigail/tests/data/test-diff-suppr/test23-alias-filter-v1.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test23-alias-filter-v1.c`
Variant adds `char inserted_member` to `S` while keeping the alias/version structure identical. Risk: one internal type change reaches three symbol names through aliasing.
