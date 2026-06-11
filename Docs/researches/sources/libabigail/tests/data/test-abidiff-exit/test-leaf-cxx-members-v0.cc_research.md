# Research: sources/libabigail/tests/data/test-abidiff-exit/test-leaf-cxx-members-v0.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-cxx-members-v0.cc`
Baseline C++ leaf-report fixture with `ops` containing changed/deleted vars and virtuals in the old version, plus `reg(ops&)` to force the type into ABI output. It exists to compare against a leaf-only report in v1. Study note: copying `ops instantiate = x;` ensures the class is materially used.
