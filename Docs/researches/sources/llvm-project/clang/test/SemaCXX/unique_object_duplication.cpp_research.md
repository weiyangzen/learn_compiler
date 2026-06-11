# Research: sources/llvm-project/clang/test/SemaCXX/unique_object_duplication.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unique_object_duplication.cpp`
- Purpose: driver TU for `-Wunique-object-duplication` tests defined mostly in the companion header.
- Important symbols/config: includes `unique_object_duplication.h`, provides one out-of-line definition `GlobalTest::Test::allowedStaticMember1`, and a couple of global booleans.
- Dependencies/integration: relies on the header to instantiate inline/global/static-local cases under different visibility/triple settings.
- Risks/study notes: this file mostly proves that objects defined only in the `.cpp` should not be diagnosed as duplicated across shared-library boundaries.
