# Research: sources/llvm-project/llvm/include/llvm/IR/CFG.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/CFG.h`
- Provides CFG traversal utilities over LLVM IR, especially predecessor/successor iterators and `GraphTraits` specializations for generic graph algorithms.
- `PredIterator` walks `BasicBlock` users and filters out non-terminator uses such as `BlockAddress`; `operator*()` returns the predecessor block via the parent terminator instruction.
- Successor helpers are thin wrappers over `Instruction::successors()` and expose block-level `succ_begin/end`, `successors()`, and size/empty helpers.
- `GraphTraits` specializations exist for `BasicBlock*`, `const BasicBlock*`, `Inverse<...>`, `Function*`, and `const Function*`; they provide entry nodes, child iteration, and node-number support via `BasicBlock::getNumber()` and function block-number epoch/max-number APIs.
- Integration role: this is the bridge between LLVM IR CFG objects and generic algorithms in `ADT/GraphTraits.h`, enabling passes to treat functions or blocks as graphs without custom adapters.
- Risks/study notes: predecessor counting is linear; `succ_*` on `BasicBlock` assumes a valid terminator; the predecessor iterator asserts that any instruction use of a block is a terminator, so malformed IR or exotic uses would trip debug assertions.
