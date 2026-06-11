# Research: sources/llvm-project/clang/test/CodeGenCXX/fp16-mangle-arg-return.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/fp16-mangle-arg-return.cpp`
- Purpose: tests Itanium mangling for direct `__fp16` arguments and function-pointer return types involving `__fp16`.
- Important symbols/config: `fp16_argument(__fp16)`, `fp16_return(__fp16 (*)(void))`; checked on `arm-arm-none-eabi` and `aarch64`.
- Dependencies/integration: validates target-dependent acceptance of direct `__fp16` while keeping mangled names stable (`Dh` encodings).
- Risks/study notes: pure ABI surface test; regressions would break symbol compatibility across targets.
