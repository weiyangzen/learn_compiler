# Research: sources/llvm-project/clang/test/Modules/safe_buffers_optout.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/safe_buffers_optout.cpp`
Purpose: regression for serializing `#pragma clang unsafe_buffer_usage begin/end` opt-out regions across modules and textual includes. Important symbols are modules `safe_buffers_test_base`, `safe_buffers_test_textual`, `safe_buffers_test_optout`, functions `base`, `sub1`, `sub1_T`, `sub2`, `textual`, and client `foo`. Integration role is that imported modular code built without `-Wunsafe-buffer-usage` stays quiet, local TU warnings still fire, and textual includes inside an opt-out region suppress warnings; risk is leaking warning state across module boundaries.
