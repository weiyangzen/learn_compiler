# Research: sources/llvm-project/clang/test/DebugInfo/Generic/unique-internal-linkage-names-dwarf.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/unique-internal-linkage-names-dwarf.cpp`
Purpose: C++ counterpart covering ordinary `static`, anonymous-namespace, and `extern "C"` internal-linkage symbols. Important symbols are `glob_foo/foo`, `glob_bar/bar`, `glob_zip/zip`. Integration is unique internal naming across C++ linkage models; risk is mangling/hash suffix format.
