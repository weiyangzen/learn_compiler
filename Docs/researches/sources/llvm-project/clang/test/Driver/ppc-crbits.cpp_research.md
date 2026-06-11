# Research: sources/llvm-project/clang/test/Driver/ppc-crbits.cpp

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-crbits.cpp`
Checks `-mcrbits`/`-mno-crbits` both at driver argv level and in emitted LLVM function attributes on Linux and AIX across pwr7-pwr10. Integration role is twofold: front-end target-feature forwarding and backend feature-string materialization; risk is low but this file is useful for seeing how PPC feature flags show up in IR attributes.
