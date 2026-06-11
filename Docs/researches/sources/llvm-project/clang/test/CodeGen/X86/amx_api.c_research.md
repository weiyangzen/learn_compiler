# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_api.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_api.c`
- Purpose/config: Typed AMX API integration test using `__tile1024i` objects, `__tile_loadd`, `__tile_dpbssd`, `__tile_dp*`, and `__tile_stored` under `+avx512f +amx-int8 +amx-bf16 +amx-fp16`. It exercises both control flow (`cond` chooses `buf` vs `buf2`) and value-passing APIs.
- Integration/risks/study notes: Key symbols are tile descriptors initialized as `{row, col}` and the internal cast boundary between `<256 x i32>` vectors and `x86_amx` values via `llvm.x86.cast.{vector,to,from}.tile`. Good study target for the higher-level AMX C API; risk is that internal helper naming or tile representation changes would churn many checks.
