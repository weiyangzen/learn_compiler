# Research: sources/llvm-project/clang/test/OpenMP/nvptx_asm_delayed_diags.c

Source group: `group-005883-da2082a7ce32`
Grouped report: `Docs/researches/groups/group-005883-da2082a7ce32_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_asm_delayed_diags.c`
- Purpose: checks when inline-asm constraint/register diagnostics are emitted immediately versus delayed until code becomes reachable from target code.
- Important symbols/configuration: macro matrix `DIAGS`, `IMMEDIATE`, `DELAYED`, `OMP5`; functions `foo`, `bar`, `t1`-`t6`; `#pragma omp declare target` and `#pragma omp target`. Expected diagnostics cover invalid constraints like `"mx"`, `"=a"`, `"=t"`, `"=la"` and unknown clobbers/registers such as `st` and `ymm0`.
- Dependencies/integration: requires registered `x86` and `nvptx` targets; host BC is generated first and reused for device semantic checking. OpenMP 4.5 vs default/OpenMP 5 modes are both exercised.
- Risks/study notes: this is sensitive to target-specific asm validation and to whether functions are considered part of device code. The `called by 'main'` notes show the delayed-diagnostic path when bad asm is only diagnosed after target reachability is known.
