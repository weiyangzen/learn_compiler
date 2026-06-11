# Research: sources/libabigail/include/abg-config.h

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/include/abg-config.h`
- Purpose: small public configuration/version API for libabigail and ABIXML metadata.
- Important symbols: `abigail::config` stores format major/minor strings, XML indent, and TU instruction suffixes; extern "C" functions `abigail_get_library_version` and `abigail_get_abixml_version`.
- Dependencies: only `<string>` at the header level.
- Integration role: lets consumers query format/library versioning and manipulate serialization-related defaults without depending on the full comparison/reader stack.
- Risks: the `extern "C"` functions take `std::string&`, so they are C-linkage only, not C language APIs; ABI consumers must still be C++-compatible.
- Study notes: the class is a lightweight value/config holder; the version query functions are the notable ABI-facing hook.
