# Research: sources/llvm-project/llvm/include/llvm/IR/InstIterator.h

Source group: `group-006202-a969819e07ba`
Grouped report: `Docs/researches/groups/group-006202-a969819e07ba_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/InstIterator.h`
- Purpose: defines `InstIterator`, a bidirectional iterator that flattens a function’s two-level `BasicBlock -> Instruction` structure into a single instruction stream.
- Important symbols/configuration: template `InstIterator<BB_t, BB_i_t, BI_t, II_t>`, concrete aliases `inst_iterator`, `const_inst_iterator`, `inst_range`, `const_inst_range`, and helper free functions `inst_begin`, `inst_end`, `instructions`.
- Dependencies: relies on `BasicBlock`, `Function`, `SymbolTableList`, and `iterator_range`.
- Integration role: provides a lightweight traversal utility for analyses/transforms that want instruction-by-instruction iteration without manually nesting loops over basic blocks.
- Risks: the header explicitly warns that moving basic blocks or instructions invalidates the iterator. Equality depends on both basic-block and instruction iterator position; decrement from end walks backward across block boundaries.
- Study notes: `advanceToNextBB()` is the key behavior: it skips empty/end-of-block states by moving to the next block’s begin. This is a wrapper over existing IR lists, not a stable snapshot.
