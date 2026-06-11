# Research: sources/llvm-project/llvm/include/llvm/IR/OperandTraits.h

Source group: `group-006216-c3638583c681`
Grouped report: `Docs/researches/groups/group-006216-c3638583c681_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/OperandTraits.h`
Purpose: low-level operand-layout traits for `User` subclasses, plus macros to generate fast typed operand accessors.

- Important symbols: `FixedNumOperandTraits`, `OptionalOperandTraits`, `VariadicOperandTraits`, and `HungoffOperandTraits`. Each defines `op_begin`, `op_end`, and operand counts for a storage regime.
- The trait implementations assume precise object layout: fixed/variadic prefix-allocated `Use` arrays are found by pointer arithmetic on `reinterpret_cast<Use*>(U)`, while “hungoff” operands are separately heap-allocated and accessed via `User::getHungOffOperands()`.
- `DECLARE_TRANSPARENT_OPERAND_ACCESSORS` / `DEFINE_TRANSPARENT_OPERAND_ACCESSORS` generate typed `getOperand`, `setOperand`, iterators, and `Op<Idx>()` helpers.
- Integration role: many IR node classes specialize `OperandTraits<T>` and use these macros to get zero-overhead operand access consistent with LLVM’s packed `User`/`Use` memory layout.
- Risks: layout is fragile. The static assertions forbid polymorphic subclasses for prefix-allocated regimes because virtual methods would disturb the expected placement of `Use` objects and corrupt use lists.
- Study notes: this file is foundational for understanding why many LLVM IR node classes avoid virtual inheritance and why operand access can be pointer-arithmetic fast.
