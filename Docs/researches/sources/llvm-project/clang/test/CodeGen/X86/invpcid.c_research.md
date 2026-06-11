# Research: sources/llvm-project/clang/test/CodeGen/X86/invpcid.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/invpcid.c`
Purpose: verifies `_invpcid` from `<immintrin.h>` lowers to `@llvm.x86.invpcid` on both 32-bit and 64-bit x86 with `+invpcid`. Important configuration is `-ffreestanding`, explicit triples, and `-target-feature +invpcid`. Integration role: ensures the header intrinsic maps directly to the backend intrinsic with the expected `uint32_t` type and descriptor pointer ABI. Risk/study note: minimal coverage only checks call formation, not descriptor layout or diagnostics.
