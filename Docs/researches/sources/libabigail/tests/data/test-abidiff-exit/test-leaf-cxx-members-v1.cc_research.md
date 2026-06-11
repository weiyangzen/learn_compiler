# Research: sources/libabigail/tests/data/test-abidiff-exit/test-leaf-cxx-members-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-cxx-members-v1.cc`
Variant changes `changed_var`/`changed_fn` from `int` to `long`, replaces deleted members with added ones at different offsets, and keeps `reg(ops&)`. Integration role is to validate concise `--leaf-changes-only` reporting for C++ class members and virtuals. Risk: vtable and data-member changes must both remain visible without redundant class-level noise.
