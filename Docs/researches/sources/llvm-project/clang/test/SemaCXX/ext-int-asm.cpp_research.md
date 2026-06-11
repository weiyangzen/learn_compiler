# Research: sources/llvm-project/clang/test/SemaCXX/ext-int-asm.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ext-int-asm.cpp`
- Purpose: verifies `_BitInt` values are rejected as inline-assembly inputs/outputs in both MS-style and GNU-style asm.
- Important configuration: requires x86 target, uses `-fasm-blocks`, `-Wimplicit-int-conversion`, `x86_64-gnu-linux`.
- Important symbols: `NotAllowedInInlineAsm(_BitInt(9) in, _BitInt(9) out)`.
- Dependencies/integration: ties new integer type support into inline-asm operand constraint/type validation.
- Risks/study notes: narrow ABI/tooling relevance; important because accepting unsupported asm operand types would surface later as backend or codegen failures instead of frontend diagnostics.
