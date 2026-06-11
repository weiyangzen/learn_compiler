# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/MergedFunctionsInfo.cpp

Source group: `group-006325-28a09a7e7e2a`
Grouped report: `Docs/researches/groups/group-006325-28a09a7e7e2a_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/MergedFunctionsInfo.cpp`
Purpose: serialize and deserialize collections of merged `FunctionInfo` records with length prefixes. Key symbols are `encode()`, `decode()`, and `getFuncsDataExtractors()`, which slices a parent `GsymDataExtractor` into per-function subextractors after validating count and declared sizes. Dependencies are `FunctionInfo`, `FileWriter`, and `GsymDataExtractor`; integration-wise this supports global data sections that bundle multiple functions. Risks/study notes: the format trusts each encoded function length once bounds-checked, so semantic corruption inside a correctly sized slice is deferred to `FunctionInfo::decode()`.
