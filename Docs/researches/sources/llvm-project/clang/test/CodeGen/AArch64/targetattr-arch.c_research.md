# Research: sources/llvm-project/clang/test/CodeGen/AArch64/targetattr-arch.c

Source group: `group-005162-bafc4708abf9`
Grouped report: `Docs/researches/groups/group-005162-bafc4708abf9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/targetattr-arch.c`
Purpose: tests whether per-function `target("arch=...")` attributes expose the right builtin and type support, and whether missing global features still produce diagnostics elsewhere. It mixes CRC, SVE, and FP16 examples.

Important symbols/configuration: `test_crc_attr` uses `arch=armv8.1-a` to enable `__crc32cd`; `test_svadd_attr` and `test_fp16_on_v9` use `arch=armv9-a` to enable SVE and FP16-related builtins. `test_error1` and `test_error2` intentionally fail under weaker global targets, guarded by `HAS8`/`HAS81`.

Dependencies/integration: depends on `<arm_acle.h>`, `<arm_fp16.h>`, and `<arm_sve.h>`. This is mostly semantic-feature gating rather than exact IR checking.

Risks/study notes: the file highlights that a function attribute can locally enable builtins, but local attribute scope does not rescue other unattributed functions. The SVE error uses the type system itself (`svint8_t` unavailable without `sve`), which is useful when studying frontend feature enforcement layers.
