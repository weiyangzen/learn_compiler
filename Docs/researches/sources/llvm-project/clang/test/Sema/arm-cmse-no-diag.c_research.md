# Research: sources/llvm-project/clang/test/Sema/arm-cmse-no-diag.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-cmse-no-diag.c`
Positive CMSE test with `-mcmse` and warning suppression. It returns/passes a union across secure boundary through `cmse_nonsecure_call`/`cmse_nonsecure_entry` without diagnostics because `-Wno-cmse-union-leak` is active. Integration is warning-control coverage.
