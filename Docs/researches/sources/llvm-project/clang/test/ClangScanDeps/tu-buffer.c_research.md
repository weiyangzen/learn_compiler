# Research: sources/llvm-project/clang/test/ClangScanDeps/tu-buffer.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/tu-buffer.c`
Exercises `-tu-buffer-path`, where the scanner is given a TU buffer path rather than a concrete `file` in the CDB command. The visible module graph (`root -> direct -> transitive`, plus textual `root/textual.h`) ensures the scanner can still discover normal module deps and record the synthetic TU as the translation-unit input.
