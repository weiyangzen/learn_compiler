# Research: sources/llvm-project/llvm/include/llvm/IR/Use.h

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Use.h`
- Purpose: defines `llvm::Use`, the operand edge from a `User` to a referenced `Value`, and the node stored in a `Value`'s use-list.
- Important symbols: `Value *Val`, `Use *Next`, `Use **Prev`, `User *Parent`; `set`, `swap`, `getOperandNo`, `zap`, `addToList`, `removeFromList`; implicit conversion/operators let a `Use` behave like `Value*`.
- Dependencies/integration: tightly coupled to `Value` and `User` via friendship; `Value::addUse` inserts into the per-value use-list, while `User` stores arrays of `Use`; C API bridging is exposed through `DEFINE_SIMPLE_CONVERSION_FUNCTIONS(Use, LLVMUseRef)`.
- Risks/study notes: list integrity depends on `Prev`/`Next` discipline; `Use::~Use` automatically unlinks, so lifetime/allocation strategy matters; `set` always removes then re-adds, which is central to RAUW/use-count correctness.
