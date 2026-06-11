# Research: sources/llvm-project/llvm/include/llvm/IR/Operator.h

Source group: `group-006216-c3638583c681`
Grouped report: `Docs/researches/groups/group-006216-c3638583c681_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Operator.h`
Purpose: utility “view” classes over both `Instruction` and `ConstantExpr`, exposing shared semantics such as opcodes, nowrap/exact flags, fast-math flags, and typed operand helpers.

- Important symbols: base `Operator`, then semantic subclasses `OverflowingBinaryOperator`, `PossiblyExactOperator`, `FPMathOperator`, and opcode-specific wrappers such as `AddOperator`, `GEPOperator`, `PtrToIntOperator`, `BitCastOperator`, `AddrSpaceCastOperator`.
- `Operator::getOpcode()` abstracts over instruction vs constant-expression. `hasPoisonGeneratingFlags()` and `hasPoisonGeneratingAnnotations()` are declared ABI methods for poison reasoning.
- `OverflowingBinaryOperator` reads/writes nowrap bits via `SubclassOptionalData`; `PossiblyExactOperator` does the same for exactness. `FPMathOperator` exposes fast-math accessors and supports FP `PHI`/`Select`/`Call` when the type is a supported FP aggregate.
- `GEPOperator` is the richest wrapper: GEP nowrap flags, index iteration, zero/constant-index queries, source/result element type queries, constant-offset accumulation, and offset collection.
- Dependencies: tightly coupled to `User` operand traits, IR opcode enums, `FastMathFlags`, `ConstantRange`, `DataLayout`, and `SubclassOptionalData` layout shared with instruction/constexpr implementations.
- Integration role: lets analysis/transforms write code against semantic operator classes without caring whether the producer is an instruction or `ConstantExpr`.
- Risks: some wrappers intentionally only recognize instruction forms (`PossiblyExactOperator`, `FPMathOperator`), while others partially support `ConstantExpr`; misuse can silently exclude constexpr cases. Also several methods depend on exact flag-bit encodings in superclass storage.
- Study notes: the transparent operand accessors are generated via `OperandTraits`, so this file and `OperandTraits.h` are best studied together.
