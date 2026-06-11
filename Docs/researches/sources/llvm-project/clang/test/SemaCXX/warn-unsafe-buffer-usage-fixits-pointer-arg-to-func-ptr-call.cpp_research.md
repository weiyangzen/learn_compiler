# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-pointer-arg-to-func-ptr-call.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-pointer-arg-to-func-ptr-call.cpp`
Purpose: verifies `.data()` / `&data()[i]` / subspan rewrites when unsafe pointers or hardened arrays are passed through function pointers. Cases include direct pointer arguments, address-of element zero/nonzero, and preincrement before the call. Integration role is function-pointer-call parity with normal call rewriting. Study note: this file isolates function-pointer invocation so diagnostics are not confused with overload logic.
