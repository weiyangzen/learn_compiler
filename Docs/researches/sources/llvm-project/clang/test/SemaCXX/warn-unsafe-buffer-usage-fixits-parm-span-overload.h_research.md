# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-span-overload.h

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-span-overload.h`
Purpose: tiny support header declaring `void baz();` so the `.cpp` test can model an overload set coming from another file. Integration role is cross-file overload detection for parameter fix-it suppression. Study note: no diagnostics or logic live here; it only shapes symbol visibility.
