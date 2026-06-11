# Research: sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config-ill-formed.yaml

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config-ill-formed.yaml`
Negative taint-config fixture. It defines a `Propagations` entry for `mySource1` with valid `DstArgs: [-1]` plus invalid extra key `NotExist`, so the parser should reject unknown fields. Study note: schema validation, not taint semantics, is the point.
