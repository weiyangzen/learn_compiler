# Research: sources/llvm-project/lld/test/COFF/thinlto-prefix-replace.ll

## Purpose
Validates `-thinlto-prefix-replace` output path rewriting and its malformed-option diagnostic.

## Important APIs/Data Structures
`opt -module-summary`, `lld-link -thinlto-index-only`, `-thinlto-prefix-replace`, filesystem path creation, and FileCheck.

## Control Flow
A module under `oldpath` is linked in index-only mode with replacement to `newpath`, and the test checks the rewritten `.thinlto.bc` appears there. A second command with `abc:def` must fail.

## Dependencies
Depends on ThinLTO backend index writing, path-prefix matching, directory creation, and option parser validation.

## Integration Points
Supports distributed build layouts where source object paths and backend output paths live under different roots.

## Risks
Bad path rewriting can overwrite source-tree artifacts or leave backend indexes where workers cannot find them.

## Test/Build Signals
The rewritten index file must exist, and the invalid option must report `expects 'old;new' format`.
