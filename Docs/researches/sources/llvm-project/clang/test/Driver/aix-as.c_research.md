# Research: sources/llvm-project/clang/test/Driver/aix-as.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aix-as.c`
Purpose: verifies AIX assembler invocation policy: system `as` for `-fno-integrated-as`, correct `-a32/-a64` and `-many`, support for `-Xassembler` and `-Wa`, multi-input handling, and `+modern-aix-as` target feature only with integrated assembler. Integration role: important driver coverage for AIX’s split integrated/system assembler behavior. Risks are order-sensitive command matching and platform-specific warnings; study note: the `CHECK-IAS`/`CHECK-NOIAS` and `CHECK-MODERN-AS-*` prefixes expose both driver job construction and cc1 feature toggles.
