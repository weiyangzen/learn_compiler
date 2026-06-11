# Research: sources/libabigail/tests/data/test-diff-filter/test42-leaf-report-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test42-leaf-report-v1.cc`
Variant extends `leaf` with `char m1` while `C` stays a pointer holder. Risk: leaf-only reporting versus repeating the change on `C` is the filtering concern.
