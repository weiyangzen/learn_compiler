# Research: sources/llvm-project/clang/test/CodeGen/mips-clobber-reg.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-clobber-reg.c`
Purpose: acceptance test for many MIPS inline-asm clobber register names. Key symbols/config: symbolic and numeric GPR names, FPU registers `$f0`..`$f31`, and MSA registers `$w0`..`$w31`; integration role is frontend parser/validation coverage for register-name spellings; study note is success is “frontend accepts the source,” not a particular IR pattern.
