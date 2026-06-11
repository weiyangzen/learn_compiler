# Research: sources/llvm-project/clang/test/Analysis/template-param-objects.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/template-param-objects.cpp`
Purpose: C++20 regression for non-type template parameter objects of class type. `dumps<Box{6}>` probes current analyzer modeling of template parameter objects and their addresses/fields, while `stable_addresses` records several FIXME-level `UNKNOWN` results that ideally should reflect the standard’s identity guarantees. Integration role: documents current limitations around symbolic representation of template parameter objects. Study note: all interesting results are intentionally imperfect, so this file is more about known gaps than locked-in precision.
