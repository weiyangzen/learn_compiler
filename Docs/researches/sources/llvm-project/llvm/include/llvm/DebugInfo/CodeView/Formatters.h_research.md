# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/Formatters.h

Source group: `group-006184-4a90721d1215`
Grouped report: `Docs/researches/groups/group-006184-4a90721d1215_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/CodeView/Formatters.h`
Purpose: adds `formatv`/stream formatting support for GUIDs and `TypeIndex`. Key symbols are `detail::GuidAdapter`, `fmt_guid(...)`, and `format_provider` specializations for `codeview::TypeIndex` and `codeview::GUID`; dependencies are LLVM formatting APIs, `GUID.h`, and `TypeIndex.h`. Integration role is user-facing printing in dumpers and diagnostics; risk is mostly representational, e.g. simple `TypeIndex` values print a decoded simple-type name while non-simple ones do not resolve through a type database.
