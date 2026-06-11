# Research: sources/llvm-project/clang/test/CodeGen/ffp-contract-fast-honor-pramga-option.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/ffp-contract-fast-honor-pramga-option.cpp`
Purpose: verifies `-ffp-contract=fast-honor-pragmas` yields `contract` FMF in basic mul-add/sub patterns. Functions `fp_contract_1`-`fp_contract_5` are straightforward probes; study note is this mode keeps contraction available while still allowing pragma overrides elsewhere.
