# Research: sources/llvm-project/clang/test/Driver/arm-security-options.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-security-options.c`
Purpose: exercises parsing of `-mbranch-protection=` for M-profile ARM, covering PAC return signing mode, A/B key choice, BTI enforcement, `standard`, invalid combinations, and incompatible architectures. Integration role: maps one compound user option into `-msign-return-address`, `-msign-return-address-key`, and `-mbranch-target-enforce`; risk is high because diagnostics, accepted combinations, and architecture gating are tightly specified.
