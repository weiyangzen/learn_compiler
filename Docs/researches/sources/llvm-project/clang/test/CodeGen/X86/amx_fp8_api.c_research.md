# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_fp8_api.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_fp8_api.c`
- Purpose/config: Typed AMX FP8 API test using `__tile1024i` operands and destination pointers. Each function checks the standard vector/tile cast sequence and the corresponding `*.internal` intrinsic.
- Integration/risks/study notes: Good reference for high-level FP8 tile APIs, mirroring the structure of the int8/bf16 AMX API tests. Risks are the same as other typed AMX tests: internal representation and helper naming are baked into checks.
