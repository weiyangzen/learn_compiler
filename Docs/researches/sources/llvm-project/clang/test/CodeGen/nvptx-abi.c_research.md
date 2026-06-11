# Research: sources/llvm-project/clang/test/CodeGen/nvptx-abi.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/nvptx-abi.c`
Purpose: validates NVPTX aggregate ABI lowering for returns and byval arguments on both 32-bit and 64-bit NVPTX triples.  
Important symbols/configuration: `float4_t`, `nested_t`, `my_function`, `bar`, `foo`, `fooN`, `baz`; checks struct return and `byval` parameter passing with alignment.  
Dependencies/integration: frontend ABI lowering for NVPTX target backends.  
Risks/study notes: ABI-facing; failures indicate calling convention breakage rather than optimization issues.
