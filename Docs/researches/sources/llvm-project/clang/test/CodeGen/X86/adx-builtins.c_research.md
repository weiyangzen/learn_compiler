# Research: sources/llvm-project/clang/test/CodeGen/X86/adx-builtins.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/adx-builtins.c`
- Purpose/config: Similar to `adc-builtins.c`, but for ADX `_addcarryx_u32/_u64` under `+adx` using `<immintrin.h>`. Checks still target the same `llvm.x86.addcarry.{32,64}` intrinsics.
- Integration/risks/study notes: Important distinction is feature gating and API surface, not different LLVM intrinsics. The constexpr coverage is only for addcarryx, so subtraction semantics remain exclusively in the ADC test.
