# Research: sources/llvm-project/clang/test/Analysis/Scalable/command-line-interface.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Scalable/command-line-interface.cpp`
CLI diagnostics test for SSAF flags on both driver and cc1. It verifies error strings for malformed `--ssaf-tu-summary-file`, unknown formats, missing extractors, and unknown extractor names. Important configuration is `FileCheck` prefix reuse via `%{filecheck}`.
