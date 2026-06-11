# Research: sources/libabigail/tests/data/test-abidiff-exit/test-leaf-more-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-more-v1.cc`
Variant changes `changed::foo` and several globals/functions from `int` to `long`, removes some symbols, and adds `added_var`/`added_fun`. Integration role is broad coverage for leaf-only reporting of additions, removals, direct changes, and indirect changes. Risk: noisy reports are easy here if redundancy filtering is weak.
