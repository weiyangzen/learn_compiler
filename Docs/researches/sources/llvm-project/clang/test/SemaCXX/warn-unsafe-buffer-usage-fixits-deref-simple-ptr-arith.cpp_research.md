# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-deref-simple-ptr-arith.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-deref-simple-ptr-arith.cpp`
Purpose: validates rewrite of `*(ptr + N)` and equivalent spacing/paren variants into indexed span access after declaration conversion. It also covers RHS-base form (`*(10 + ptr)`), nested parentheses, and intentionally unsupported negative/subtractive forms. Integration role is source-range robustness: fix-it offsets must land correctly across many token layouts. Study note: the `BindingDecl` example documents another unsupported source-location shape.
