# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/atomics.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/atomics.c`
- Purpose: validates that C11 atomics of widths 8/32/64 bits are emitted inline on LoongArch32/64, demonstrating `MaxAtomicInlineWidth` coverage.
- Important symbols/integration: `test_i8_atomics`, `test_i32_atomics`, `test_i64_atomics`, `<stdatomic.h>`, and `__c11_atomic_*` builtins lowered to `load atomic`, `store atomic`, and `atomicrmw add`. Risk: narrow but important backend/frontend contract around lock-free width support.
