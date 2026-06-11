# Research: sources/llvm-project/clang/test/Templight/templight-default-func-arg.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Templight/templight-default-func-arg.cpp`
Purpose: validates Templight tracing for a default function argument on a function template call with explicit template args. `foo<int>()` should emit explicit substitution, deduced substitution, instantiation, default-function-argument instantiation, then another instantiation pass. Integration role is event sequencing fidelity.
