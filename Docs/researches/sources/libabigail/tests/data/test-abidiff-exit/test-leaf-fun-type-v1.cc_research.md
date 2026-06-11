# Research: sources/libabigail/tests/data/test-abidiff-exit/test-leaf-fun-type-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-fun-type-v1.cc`
Variant changes the callback to `char (*munge)(long,bool)`. Integration role is to ensure a local function-pointer type change is reported as a leaf change to `ops`. Risk: tooling should not collapse it into an unhelpful generic “struct changed” message.
