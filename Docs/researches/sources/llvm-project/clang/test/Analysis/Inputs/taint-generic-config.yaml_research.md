# Research: sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config.yaml

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config.yaml`
Main generic taint configuration example. It defines `Propagations`, `Filters`, and `Sinks`, including scoped names, return-value index `-1`, variadic source/destination propagation, and sanitizers like `sanitizeCmd`. Integration role is to drive configurable taint analysis; study note: the comments document the intended contract for each schema entry and are effectively part of the test oracle.
