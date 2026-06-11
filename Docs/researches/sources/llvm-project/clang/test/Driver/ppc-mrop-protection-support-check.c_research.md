# Research: sources/llvm-project/clang/test/Driver/ppc-mrop-protection-support-check.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-mrop-protection-support-check.c`
Gates `-mrop-protect` by CPU generation and 64-bit target form. It proves acceptance on pwr8/pwr10 PPC64LE with `__ROP_PROTECT__`, rejection on pwr7, and blanket rejection on 32-bit PPC/AIX targets; integration role is security-feature availability enforcement. Risk is platform-policy churn.
