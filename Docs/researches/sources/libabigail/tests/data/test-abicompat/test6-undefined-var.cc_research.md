# Research: sources/libabigail/tests/data/test-abicompat/test6-undefined-var.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test6-undefined-var.cc`
Consumer-side shared object that imports global pointers `bar` and `foo`, treats them as `S0*`/`S1*`, and dereferences member `m0`. It depends on the v0 header layout and on data-symbol resolution rather than function calls. Risk: pointee layout drift can break binaries even when the exported variable types stay spelled the same.
