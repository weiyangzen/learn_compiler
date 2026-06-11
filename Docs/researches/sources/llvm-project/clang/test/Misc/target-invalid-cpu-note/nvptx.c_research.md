# Research: sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/nvptx.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/nvptx.c`
NVPTX invalid CPU list test, including `sm_*` and AMDGPU/offload-related names surfaced by shared target code. Uses implicit-check-not to avoid stray alphanumerics. Risk/study: wide list couples frontend diagnostics to backend target registry.
