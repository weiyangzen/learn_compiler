# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/SanitizerCoverage.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/SanitizerCoverage.h`
Purpose: declares sanitizer coverage instrumentation pass. Key symbols: `SanitizerCoveragePass`, `SanitizerCoverageOptions`, `VFS`, `Allowlist`, `Blocklist`. Dependencies: `SpecialCaseList`, VFS, `Instrumentation.h`. Integration: module pass instruments functions, adds init calls/globals, and filters instrumentation via allow/block lists. Risks/study notes: filtering policy is file-driven and persisted in pass state; coverage layout/runtime init are external contracts.
