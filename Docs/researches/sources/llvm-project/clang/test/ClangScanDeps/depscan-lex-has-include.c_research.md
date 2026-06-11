# Research: sources/llvm-project/clang/test/ClangScanDeps/depscan-lex-has-include.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/depscan-lex-has-include.c`
Lexer-focused dependency-scan test for `__has_include`. It verifies that `<something/something.h>` is treated as a literal header-name token regardless of a `something` macro, and that malformed syntax still surfaces parser-style diagnostics.
