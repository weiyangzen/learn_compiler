# Research: sources/llvm-project/clang/test/CodeGen/AMDGPU/sanitizer.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/AMDGPU/sanitizer.c`
- Purpose: verifies `-fsanitize=function` attaches `!func_sanitize` metadata to normal device functions but not as a kernel-side decoration change; the kernel just calls the sanitized function.
- Important symbols/integration: `function`, `[[clang::device_kernel]] kernel`, and metadata payload `!{i32 -1056584962, i32 1717976574}`. Study note: this is mostly frontend metadata plumbing, not sanitizer runtime behavior.
