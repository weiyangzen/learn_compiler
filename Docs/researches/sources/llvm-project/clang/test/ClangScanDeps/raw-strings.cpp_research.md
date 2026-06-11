# Research: sources/llvm-project/clang/test/ClangScanDeps/raw-strings.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/raw-strings.cpp`
Large lexical regression for dependency scanning through disabled raw-string-heavy code. `tu.c` contains many malformed-looking/raw-prefix/escaped-newline combinations that should not confuse include extraction; the expected headers distinguish cases that must be skipped (`header2.h`) from those still visible, so this is mainly a tokenizer robustness study.
