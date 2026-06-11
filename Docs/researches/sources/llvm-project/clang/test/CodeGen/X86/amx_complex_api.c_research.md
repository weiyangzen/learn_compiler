# Research: sources/llvm-project/clang/test/CodeGen/X86/amx_complex_api.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/amx_complex_api.c`
- Purpose/config: Typed API test for AMX complex FP16 operations under `+amx-bf16 +amx-complex`. It covers `__tile_cmmimfp16ps` and `__tile_cmmrlfp16ps` on `__tile1024i` operands.
- Integration/risks/study notes: The integration pattern matches other typed AMX APIs: vector-to-tile cast, internal intrinsic call, tile-to-vector cast back. Coverage is focused only on API wiring, so operand validation lives in sibling error tests.
