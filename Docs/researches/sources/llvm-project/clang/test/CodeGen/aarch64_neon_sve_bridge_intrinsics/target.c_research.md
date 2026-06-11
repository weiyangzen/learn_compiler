# Research: sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/target.c

Source group: `group-005737-6d5b8d639701`
Grouped report: `Docs/researches/groups/group-005737-6d5b8d639701_research.md`

## `sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/target.c`
- Purpose: semantic gating test for bridge intrinsics under function-level target attributes.
- Important symbols/config: `target_sve` is `target("sve")`; `target_svebf16` is `target("sve,bf16")`; `base` intentionally calls the same APIs without required features and carries `expected-error` annotations.
- Dependencies/integration: `-verify` mode plus `<arm_neon_sve_bridge.h>`. No IR matching; success is correct acceptance/rejection during semantic analysis.
- Integration role: ensures bridge APIs are only usable where the corresponding SVE/BF16 types are legal.
- Risks: diagnostic text is user-facing and can be brittle if wording changes.
- Study notes: visible errors show the real gate is often the SVE vector type itself, not just the intrinsic name.
