# Research: sources/llvm-project/clang/test/InterfaceStubs/template-template-parm-decl.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/template-template-parm-decl.cpp`
Purpose: parser coverage for template-template parameters. Important symbol: `template<template<typename...> class a> struct S6`. Integration: should emit no symbols. Risk/study: AST-only regression guard.
