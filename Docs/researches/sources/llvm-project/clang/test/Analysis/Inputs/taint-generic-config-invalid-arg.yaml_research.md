# Research: sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config-invalid-arg.yaml

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config-invalid-arg.yaml`
Negative taint-config fixture for bad argument indexing. `DstArgs: [-2]` uses an invalid special index, likely testing validator bounds for destination arguments. Integration role is failure-path coverage for YAML config loading.
