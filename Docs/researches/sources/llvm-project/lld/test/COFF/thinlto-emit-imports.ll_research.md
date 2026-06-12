# Research: sources/llvm-project/lld/test/COFF/thinlto-emit-imports.ll

## Purpose
Tests `-thinlto-emit-imports-files` in index-only distributed ThinLTO mode, including empty summaries and write failures.

## Important APIs/Data Structures
`opt -module-summary`, `lld-link -thinlto-index-only`, `-thinlto-emit-imports-files`, import files, `.thinlto.bc` index files, `chmod`, and FileCheck.

## Control Flow
Three bitcode modules are linked in index-only mode. The importing module's `.imports` file must list one dependency, non-importing and empty-summary modules get empty files, and a read-only imports file must produce a clear open error. A final non-index-only link must not create imports files.

## Dependencies
Depends on ThinLTO import analysis, distributed backend file emission, filesystem error handling, and non-root-user permissions.

## Integration Points
Covers build-system-facing artifacts needed to schedule distributed ThinLTO backends.

## Risks
Missing empty imports/index files can stall distributed builds; writing imports outside index-only mode can create stale artifacts.

## Test/Build Signals
The test checks file counts, file existence, expected import path text, `%errc_EACCES`, and absence of files outside index-only mode.
