# Research: sources/llvm-project/clang/test/CodeGenCXX/amdgpu-buffer-rsrc-typeinfo.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/amdgpu-buffer-rsrc-typeinfo.cpp`
- Purpose: Same RTTI smoke test pattern for `__amdgpu_buffer_rsrc_t`.
- Key points: checks both `_ZTS...` type name string and `_ZTI...` typeinfo object using `__fundamental_type_info`. Study note: useful alongside the other AMDGPU typeinfo files to confirm builtin-resource types get RTTI support.
