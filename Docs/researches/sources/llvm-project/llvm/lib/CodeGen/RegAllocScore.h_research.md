# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocScore.h

Source group: `group-006300-4bfad6f00929`
Grouped report: `Docs/researches/groups/group-006300-4bfad6f00929_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocScore.h`
- Purpose: lightweight API/data model for regalloc scoring.
- Important symbols: `RegAllocScore` counter fields and event updaters (`onCopy`, `onLoad`, etc.), comparison operators, `getScore`, and the two `calculateRegAllocScore` declarations.
- Dependencies: only forward declarations plus `function_ref`, keeping the header small and test-friendly.
- Integration role: shared contract for any pass or test that wants to compute or compare allocator-quality scores without depending on score implementation details.
- Risks: score contents are mutable counters with no normalization or provenance tracking, so comparisons are only meaningful for the same function/scoring weights; ABI test annotations (`LLVM_ABI_FOR_TEST`) indicate some methods are exercised externally.
- Study notes: the semantic rule is explicit here: lower score is better when comparing policies for the same function.
