# Research: sources/llvm-project/clang/test/Driver/ppc-f128-support-check.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-f128-support-check.c`
Feature-gating test for `-mfloat128` on PPC64LE Linux. It proves `__FLOAT128__` is available by default on newer CPUs/with VSX, and that older CPUs or `-mno-vsx` reject the option; integration role is option-validation plus predefined-macro exposure. Risk is backend capability drift across PPC generations.
