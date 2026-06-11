# Research: sources/libabigail/tests/data/test-read-write/test6.xml

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-read-write/test6.xml`
Enum-focused fixture with two separate `enum_foo` declarations: a global `char`-backed enum and a namespaced `foo::enum_foo` backed by `int32`. Important details are duplicate enumerator values (`e2`, `e3`, `e4`) and explicit underlying-type references. This is useful for testing namespace scoping and enum layout fidelity; risks are name collisions and incorrect preservation of aliased enumerator values.
