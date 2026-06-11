# Research: sources/libabigail/tests/data/test-diff-filter/test26-qualified-redundant-node-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test26-qualified-redundant-node-v0.cc`
Qualified redundant-node baseline. Nested type `FooStruct::Embedded` is referenced by pointers in `S`, then `typedef S TypedefOfS` and `typedef const TypedefOfS ConstTypedefOfS` feed `foo(ConstTypedefOfS*)`. Integration role: ensure qualified/typedef wrapper nodes don’t cause duplicated reporting.
