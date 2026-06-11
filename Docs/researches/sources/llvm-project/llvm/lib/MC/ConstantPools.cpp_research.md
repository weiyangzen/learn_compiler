# Research: sources/llvm-project/llvm/lib/MC/ConstantPools.cpp

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/MC/ConstantPools.cpp`
Purpose: implements per-section assembler constant pools with entry deduplication and emission.

Important symbols/configuration:
- `ConstantPool::addEntry` reuses entries for identical `MCConstantExpr` or `MCSymbolRefExpr` plus size.
- `emitEntries` naturally aligns each entry, emits a temp label, writes the value, and clears the pool.
- `AssemblerConstantPools` owns a `Section -> ConstantPool` map and supports emit-all, emit-current-section, cache clear, and add-entry operations.

Dependencies:
- Uses `MCStreamer`, `MCSection`, `MCExpr`, `MCContext`, and data-region directives.

Integration role:
- Shared MC utility for targets/assemblers that need literal pool style emission into the current section.

Risks:
- Deduplication only handles simple constant and symbol-ref expressions; more complex expressions always create new entries.
- Cache clearing is section-local and explicit, so reordering emission can affect reuse.

Study notes:
- The returned expression is always a symbol reference to the emitted temp label, not the original constant.
