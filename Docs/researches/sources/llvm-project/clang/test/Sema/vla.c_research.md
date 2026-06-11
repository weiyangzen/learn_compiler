# Research: sources/llvm-project/clang/test/Sema/vla.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/vla.c`
- Purpose: broad VLA semantic regression suite covering scope/storage restrictions, constant folding, prototype rules, jumps over VLAs, and VLA pointer compatibility.
- Important symbols: many PR-tagged cases; examples include file-scope VLA rejection, `extern`/`static` restrictions, star bounds in prototypes, folded-to-constant-array extensions, and `VLAPtrAssign`.
- Dependencies/integration: `-pedantic -verify`; combines core type-system checks with flow analysis (`goto` over VLA initialization) and GNU-extension handling.
- Risks/study notes: this is one of the more representative VLA tests in Sema; study the difference between true VLAs, variably modified types, and arrays Clang folds to constants as extensions.
