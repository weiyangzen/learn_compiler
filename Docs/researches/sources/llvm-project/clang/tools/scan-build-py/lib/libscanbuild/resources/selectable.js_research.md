# Research: sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/resources/selectable.js

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/resources/selectable.js`
Adds checkbox-driven bug-row filtering to generated HTML reports. Main functions are `SetDisplay`, `CopyCheckedStateToCheckButtons`, `returnObjById`, and `ToggleDisplay`, with global state in `NumUnchecked`. It integrates with the checkbox markup emitted by `bug_summary`. Risks: uses old DOM APIs and exact `className == RowClass` matching, so multi-class rows would not behave as expected.
