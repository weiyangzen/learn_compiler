# Research: sources/llvm-project/clang/test/DebugInfo/CXX/callsite-base.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/callsite-base.cpp`
Purpose: checks `!call_target` metadata on virtual calls for base-class methods under DWARF5, and absence of that metadata under DWARF4. Key symbols are `CBase::f1/f2/f3` and `bar`; integration is call-site debug info plus class/type completion. Study note: this file contrasts declaration-only, out-of-line, and inline virtuals.
