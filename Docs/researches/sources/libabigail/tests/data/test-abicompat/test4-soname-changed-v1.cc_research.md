# Research: sources/libabigail/tests/data/test-abicompat/test4-soname-changed-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test4-soname-changed-v1.cc`
New provider changes SONAME to `.so.1` and adds `func1` while keeping `func0`. Integration role is to show that added symbols do not negate a SONAME-level incompatibility signal. Risk: consumers linked against the old SONAME may fail even if required exports still exist.
