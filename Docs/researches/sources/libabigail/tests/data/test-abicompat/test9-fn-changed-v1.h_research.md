# Research: sources/libabigail/tests/data/test-abicompat/test9-fn-changed-v1.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test9-fn-changed-v1.h`
Updated header where `S` gains `char m1` and initializes it in the constructor. Function surface is unchanged, so the ABI change is carried by the referenced type. Risk: C++ object layout and padding make this more than a cosmetic header edit.
