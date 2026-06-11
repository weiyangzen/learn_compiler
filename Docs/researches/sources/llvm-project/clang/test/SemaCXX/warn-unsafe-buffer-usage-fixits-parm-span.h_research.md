# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-span.h

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-span.h`
Purpose: support header containing `void simple(int *p);` so the `.cpp` test can verify fix-its emitted into included files as well as the current source. Integration role is cross-FileID fix-it coverage. Study note: header content is intentionally minimal.
