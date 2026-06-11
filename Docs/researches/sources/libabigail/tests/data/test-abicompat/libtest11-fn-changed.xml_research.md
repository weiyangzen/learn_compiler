# Research: sources/libabigail/tests/data/test-abicompat/libtest11-fn-changed.xml

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/libtest11-fn-changed.xml`
ABIXML corpus-group fixture describing two shared libraries, one exporting `first_func`, `second_func`, and `foo`’s constructor ABI, the other exporting `_Z3fooP2S0`. Dependencies are recorded explicitly via `<elf-needed>` and undefined symbol lists; this is used to drive `abicompat`/ABIXML-based compatibility checks without rereading ELF/DWARF. Study note: it preserves mangled names, weak aliases, source locations, and type hashes, so tests can distinguish symbol-surface changes from type-layout changes.
