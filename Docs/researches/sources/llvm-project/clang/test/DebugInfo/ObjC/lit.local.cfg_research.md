# Research: sources/llvm-project/clang/test/DebugInfo/ObjC/lit.local.cfg

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/DebugInfo/ObjC/lit.local.cfg`
Purpose: local lit config marking Objective-C debug-info tests unsupported on AIX and z/OS. Important config is `unsupported_platforms` plus a feature check against `config.available_features`. Integration role: test-suite gating only. Risk/study: minimal but platform feature names must stay in sync with lit feature registration.
