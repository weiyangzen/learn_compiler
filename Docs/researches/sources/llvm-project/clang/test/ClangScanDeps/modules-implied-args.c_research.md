# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-implied-args.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-implied-args.c`
Verifies round-trippable command canonicalization for module scans, specifically that `-ffast-math` stays explicit while its implied low-level options (`-menable-no-infs`, `-menable-no-nans`, `-mreassociate`) are not re-emitted after module option normalization. Dependencies are minimal (`module.modulemap`, `mod.h`, `tu.c`); study this for how scan output distinguishes user args from driver-implied args.
