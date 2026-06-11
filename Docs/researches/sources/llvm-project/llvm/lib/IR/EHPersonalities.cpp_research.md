# Research: sources/llvm-project/llvm/lib/IR/EHPersonalities.cpp

Source group: `group-006349-846b3683606c`
Grouped report: `Docs/researches/groups/group-006349-846b3683606c_research.md`

## `sources/llvm-project/llvm/lib/IR/EHPersonalities.cpp`
- Purpose: classifies exception-handling personalities, exposes canonical names/defaults, checks invoke simplification safety, and colors Windows EH funclets.
- Important symbols: `classifyEHPersonality` maps symbol names to `EHPersonality`; `getEHPersonalityName` reverses known enums; `canSimplifyInvokeNoUnwind` rejects async-EH-sensitive cases; `colorEHFunclets` computes block-to-funclet color sets.
- Dependencies/integration: depends on `Function` personality constants, target triple quirks (notably Windows ARM64EC `#` prefix), CFG successor/predecessor traversal, and EH pad/catchreturn instructions.
- Risks: personality matching is string-based and target-sensitive; `getEHPersonalityName` deliberately rejects `Rust` and `Unknown`; funclet coloring uses worklist propagation and special catch-return recoloring, so malformed EH CFGs would stress it.
- Study notes: `colorEHFunclets` is the most algorithmic part here and matters for WinEH preparation/lowering.
