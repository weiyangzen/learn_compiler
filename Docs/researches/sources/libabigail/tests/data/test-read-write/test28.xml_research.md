# Research: sources/libabigail/tests/data/test-read-write/test28.xml

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-read-write/test28.xml`
Companion ABIXML corpus for the same shared object and source, but without the visible `architecture` attribute on `<abi-corpus>`. It preserves the same core ABI surface: needed DSOs, function symbol table, `foo`/`bar`, `std`/`__gnu_cxx` type graphs, and imported libc declarations. Study it as the baseline for serializer comparisons where presence/absence of top-level corpus metadata may be significant; same brittleness applies around stable type IDs, mangled names, and toolchain-specific header paths.
