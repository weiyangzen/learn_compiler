# Research: sources/llvm-project/clang/test/CodeGen/loader-replaceable-function.cpp

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/loader-replaceable-function.cpp`
Purpose: verifies `-loader-replaceable-function=` marks specified functions with the `loader-replaceable` attribute, including a C++ mangled name. Important symbols are `override_me`, `override_me_cpp`, and control function `dont_override_me`. Dependencies are MSVC x86_64 triple and exact symbol naming. Integration role: option-driven function attribute emission for loader interposition semantics. Risk: matching is by final symbol name, so mangling correctness matters.
