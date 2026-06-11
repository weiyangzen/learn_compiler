# Research: sources/llvm-project/clang/test/Misc/diag-template-diffing-cxx11.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/diag-template-diffing-cxx11.cpp`
- Purpose/integration: massive regression suite for C++11 template-diff diagnostics under normal, non-elided, and tree modes across many template-argument categories.
- Risks/study notes: this file is effectively a specification for how Clang explains template mismatches; it covers defaults, packs, aliases, qualifiers, pointers, template-template params, non-type args, and conversions.
