# Research: sources/llvm-project/clang/test/ClangScanDeps/generate-modules-path-args.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/generate-modules-path-args.c`
Tests how scan-deps regenerates module-side `-serialize-diagnostic-file`, `-dependency-file`, and `-MT` arguments from TU inputs. The split module `Mod` and TU verify presence/absence of those args, plus insertion of `-module-file-deps=direct` in both module and TU commands.
