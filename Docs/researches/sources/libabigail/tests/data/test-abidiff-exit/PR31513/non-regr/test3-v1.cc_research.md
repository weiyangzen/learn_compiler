# Research: sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test3-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR31513/non-regr/test3-v1.cc`
Derived-class variant whose `base` adds `float m2`. This changes alignment and padding more strongly than the `char` addition in test2. Study note: useful for verifying that inheritance-induced layout shifts are not underreported.
