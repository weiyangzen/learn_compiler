# Research: sources/llvm-project/clang/test/SemaCXX/cxx11-attr-print.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx11-attr-print.cpp`
Purpose: golden printer test for GNU, C++11, C11, MS, and template-instantiated attributes. Important symbols: aligned/deprecated/warn_unused_result/noreturn declarations, `template <typename T> struct S`, and attributed `using Small2`. Dependencies are `-ast-print`, attribute normalization, and spelling preservation across declaration kinds. Integration role: validates how sema-stored attributes round-trip back to source-like text. Risk/study note: several `FIXME`s show accepted printer mismatches, so this file documents current output more than ideal output.
