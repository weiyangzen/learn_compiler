# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-full-by-mult-mod-names-diagnostics.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-full-by-mult-mod-names-diagnostics.c`
Mixed valid/invalid by-name scan test. Requested modules `modA,root,modB,modC,root2` should yield clean JSON for `root`/`root2` while independently reporting fatal “module not found” diagnostics for each missing module.
