# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-ppa2.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-ppa2.c`
- Purpose: z/OS assembly-output test for PPA2 record bytes emitted by Clang for C vs C++.
- Important symbols/config: `RUN:` invokes `-S` for `s390x-ibm-zos` in C and C++; `CHECK-C` expects bytes `03 00 22 04`, while `CHECK-CXX` expects `03 01 22 04`. The label pattern allows multiple assembler naming variants.
- Dependencies/integration: checks textual assembly directives `DS`, `DC`, and `AD(CELQSTRT-...)`, so it validates target-specific object metadata emission rather than LLVM IR.
- Risks/study notes: fragile to assembler syntax formatting but intentionally tolerant on label spelling. The first two bytes are the semantic payload: language mode must alter the second byte.
