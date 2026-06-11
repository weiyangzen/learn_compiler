# Research: sources/llvm-project/clang/test/Sema/ms_abi-sysv_abi.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/ms_abi-sysv_abi.c`
- Purpose: checks `ms_abi` and `sysv_abi` attribute subject restrictions and incompatibility rules.
- Key symbols: variable misuses `var1`/`var2`, conflicting declarations `foo3`/`foo4`, and `bar`/`bar2`.
- Integration/risk/study: focuses on calling-convention type compatibility on x86_64 Linux; one comment notes an imperfect diagnostic spelling (“cdecl” instead of `sysv_abi`).
