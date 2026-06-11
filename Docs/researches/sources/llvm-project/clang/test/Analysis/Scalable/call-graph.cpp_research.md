# Research: sources/llvm-project/clang/test/Analysis/Scalable/call-graph.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Scalable/call-graph.cpp`
Split-file based SSAF extraction test for `CallGraph` summaries. It compiles `caller.cpp` and `polymorphic.cpp` separately with `--ssaf-extract-summaries=CallGraph`, then `FileCheck`s fields like `pretty_name`, `def`, `direct_callees`, and `virtual_callees`. Integration role is end-to-end extractor validation for both direct and virtual calls.
