# Research: sources/libabigail/tests/data/test-abidiff-exit/test-leaf-peeling-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-leaf-peeling-v1.cc`
Variant changes pointer depth, array element type size, lvalue ref to rvalue ref, pointer to reference, and triple-pointer depth; `var6` flips array dimensions. Integration role is to probe leaf-only reporting for wrapped types and a known TODO on multidimensional arrays. Risk: some of these are semantically local but challenging to classify consistently.
