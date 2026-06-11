# Research: sources/llvm-project/clang/test/Analysis/lambdas.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/lambdas.cpp`
- Purpose: broad lambda semantics suite covering capture modes, deferred invocation, nested lambdas, `this`, function pointers, VLAs, templates, dead-store interaction, and CFG dumping.
- Key configuration: two analysis modes toggle `inline-lambdas`; third RUN dumps CFG for FileCheck. The `NO_INLINING` branch expects no diagnostics.
- Important symbols: `basicCapture`, `deferredLambdaCall`, `multipleCaptures`, `testAliasingBetweenParameterAndCapture`, `RandomClass`, `DontCrash`, dead-store tests, and `invalidate_static_on_unknown_lambda`.
- Dependencies: simulated C++ headers; `debug.DumpCFG`; FileCheck patterns at file end.
- Integration role: central regression coverage for lambda capture materialization and side effects across analyzer subsystems: inlining, dead stores, reachability, and CFG generation.
- Risks/study notes: the file deliberately distinguishes copied references vs referenced references, mutable lambda state persistence across repeated calls, and conservative behavior when inlining is disabled.
