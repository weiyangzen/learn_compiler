# Research: sources/llvm-project/clang/test/Analysis/Scalable/downgradable-errors.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Scalable/downgradable-errors.cpp`
Diagnostic policy test for SSAF warnings/errors. The same bad `--ssaf-tu-summary-file=foobar` input is expected as an error by default, a warning under `-Wno-error=scalable-static-analysis-framework`, and fully silenced under `-Wno-scalable-static-analysis-framework`. Integration role is warning-group plumbing.
