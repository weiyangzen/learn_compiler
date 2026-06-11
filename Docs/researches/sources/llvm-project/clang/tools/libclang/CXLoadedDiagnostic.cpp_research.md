# Research: sources/llvm-project/clang/tools/libclang/CXLoadedDiagnostic.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/CXLoadedDiagnostic.cpp`
- Purpose: implements deserialization of persistent/serialized diagnostics into libclang `CXDiagnosticSet` objects and exposes loaded-diagnostic behavior.
- Important symbols/config: `CXLoadedDiagnosticSetImpl` stores copied strings and virtual file entries in a bump allocator; `makeLocation` tags persistent locations by setting low bit of `ptr_data[0]`; `DiagLoader` subclasses `SerializedDiagnosticReader` and fills categories, warning flags, files, ranges, fix-its, and nested diagnostics.
- Dependencies/integration/risk: depends on serialized diagnostics reader, `CXFile`, `CXString`, and `clang_getRange`; integrates with `clang_loadDiagnostics`. Risk centers on the custom encoded-location ABI, trusting serialized IDs to map into `Files`, and bounded-but-still-manual string length checks (`>65536` treated as corruption).
