# Research: sources/llvm-project/clang-tools-extra/unittests/clang-doc/MergeTest.cpp

## Purpose
This unit test validates clang-doc merging of partially emitted documentation records. It checks that separate `Info` fragments for namespaces, records, functions, and enums combine into a single expected representation without aliasing source child objects.

## Important APIs and Data Structures
The tests exercise `mergeInfos`, `mergeSingleInfo`, `Info`, `NamespaceInfo`, `RecordInfo`, `FunctionInfo`, `EnumInfo`, `SmallVector<Info *>`, and `doc::PersistentArena`. Expected results are checked through helpers such as `CheckNamespaceInfo`, `CheckRecordInfo`, `InfoAsNamespace`, and similar conversions from `ClangDocTest.h`.

## Control Flow
Each test builds one or more source info objects with overlapping names and child collections. The batch path calls `mergeInfos(Infos)`. The incremental path creates a reduced `Info`, calls `mergeSingleInfo` for each source, and then compares the reduced object. Later tests follow the same pattern for records, functions, and enums.

## Dependencies
The file depends on clang-doc representation classes, merge implementation declarations from `Representation.h`, test helper comparison routines, LLVM containers, and GoogleTest.

## Integration Points
Merging is the boundary between AST serialization fragments and final generator input. These tests protect behavior needed when multiple declarations or translation units contribute partial children, locations, base records, members, and comments.

## Risks
The merge behavior is sensitive to ownership and lifetime. The single-merge test explicitly asserts that child function nodes are deep-copied rather than pointing back into source stack objects. If new fields are added to representation types, these tests may need expansion to ensure those fields are merged instead of dropped.

## Test and Build Signals
Passing tests indicate that clang-doc can reduce multiple emitted info fragments into stable aggregate objects. Failures usually point to changed merge ordering, lost children, missing deep copy behavior, or representation field drift.
