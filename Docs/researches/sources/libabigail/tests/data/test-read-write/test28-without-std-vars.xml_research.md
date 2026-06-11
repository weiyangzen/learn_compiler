# Research: sources/libabigail/tests/data/test-read-write/test28-without-std-vars.xml

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/data/test-read-write/test28-without-std-vars.xml`
Large ABIXML fixture describing an `abi-corpus` for `libtest24-drop-fns.so` on `elf-amd-x86_64`. Important symbols are exported C++ functions `foo`/`bar`, ELF symbol tables, `std::string`/allocator/type graph, and many imported libc/libstdc++ declarations that exercise read/write preservation of a rich corpus. Integration role is round-trip testing of libabigail’s XML reader/writer against a realistic DWARF-derived corpus; risks are heavy brittleness to compiler/libstdc++ versioned paths, type-id graph integrity, and accidental serializer changes that drop attributes like `architecture`, symbol bindings, or nested type references.
