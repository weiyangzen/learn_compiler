# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R700Instructions.td

Source group: `group-006454-a85864afe46f`
Grouped report: `Docs/researches/groups/group-006454-a85864afe46f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R700Instructions.td`
Purpose: small TableGen slice adding R700-only instruction definitions/predicates. Important symbols: predicate `isR700` and gated instruction defs `SIN_r700` / `COS_r700`. Integration/risk: generation-specific instruction availability is expressed narrowly here; study together with other instruction `.td` files because this file only shows the delta.
