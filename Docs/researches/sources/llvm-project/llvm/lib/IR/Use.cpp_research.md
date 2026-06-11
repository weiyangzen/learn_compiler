# Research: sources/llvm-project/llvm/lib/IR/Use.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/Use.cpp`
Purpose: low-level implementation of `Use`, the edge object linking `User` operands to `Value` use-lists.

Important symbols/configuration:
- `Use::swap`: swaps two uses while repairing intrusive use-list backpointers.
- `Use::getOperandNo`: computes operand index by pointer arithmetic against `User::op_begin()`.
- `Use::zap`: destroys a range of `Use` objects and optionally frees storage.

Dependencies:
- `User` layout guarantees and operand array contiguity.
- Intrusive use-list invariants via `Val`, `Next`, `Prev`.

Integration role:
- Fundamental memory and bookkeeping primitive for operand management throughout LLVM IR.

Risks:
- Pointer/backpointer manipulation is fragile; correctness depends on exact invariants.
- `getOperandNo` assumes the `Use` belongs to the current user’s contiguous operand buffer.

Study notes:
- Small file, but this is core IR ownership machinery; mistakes here would corrupt all use-def chains.
