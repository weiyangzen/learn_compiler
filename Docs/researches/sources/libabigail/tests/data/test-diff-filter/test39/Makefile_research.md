# Research: sources/libabigail/tests/data/test-diff-filter/test39/Makefile

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test39/Makefile`
Build script for another package-level opaque-type test. It separately links `test39-v0` from `test39-*-v0.c` and `test39-v1` from the `v1` set plus shared `test39-main.c`; integration role is comparing two packages with same public header shape but differing private struct definitions across TUs.
