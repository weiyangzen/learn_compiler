# Research: sources/llvm-project/clang/test/Modules/lsv-debuginfo.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/lsv-debuginfo.cpp`
Purpose/role: checks `-gmodules`/PCM debug info under local submodule visibility. Important symbols/configuration: `-fmodule-format=obj`, `-dwarf-ext-refs`, `-mllvm -debug-only=pchcontainer`, optional `WITH_NAMESPACE`, and `CHECK` lines asserting `@__clang_ast` plus full `DICompositeType` definitions. Dependencies/integration: includes `<B/B.h>` from `%S/Inputs/lsv-debuginfo`. Risks/study notes: ensures unanchored imported types still carry enough debug metadata in module containers.
