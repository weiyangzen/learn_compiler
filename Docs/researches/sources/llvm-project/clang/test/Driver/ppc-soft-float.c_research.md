# Research: sources/llvm-project/clang/test/Driver/ppc-soft-float.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-soft-float.c`
IR feature-bundle regression for `-msoft-float` on pwr10. It shows soft-float disables not just `hard-float` but VSX/Altivec/direct-move/float128/MMA/power-vector/crypto-related features, while the default path keeps them enabled; integration role is verifying that soft-float is a broad capability mask, not a single toggle.
