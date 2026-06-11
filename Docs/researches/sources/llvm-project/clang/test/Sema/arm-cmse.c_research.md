# Research: sources/llvm-project/clang/test/Sema/arm-cmse.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-cmse.c`
Main CMSE semantic and warning test. It validates attribute placement/arguments, incompatibility of secure vs non-secure function-pointer types, internal-linkage restrictions for `cmse_nonsecure_entry`, ignored application to variables, and union-leak warnings across security boundaries in parameters and returns. This is a key file for ARMv8-M security ABI diagnostics.
