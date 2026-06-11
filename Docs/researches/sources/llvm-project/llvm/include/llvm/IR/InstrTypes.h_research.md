# Research: sources/llvm-project/llvm/include/llvm/IR/InstrTypes.h

Source group: `group-006203-eebdd3109a4a`
Grouped report: `Docs/researches/groups/group-006203-eebdd3109a4a_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/InstrTypes.h`

- Purpose: defines higher-level typed instruction families layered on top of `Instruction`: unary/binary ops, casts, compares, call-like instructions, operand bundles, and funclet pads. This is the main “typed IR API” header for constructing and interrogating many LLVM IR instructions.
- Important symbols:
  - `FastMathFlagsStorage`: mixin storage for FP-capable instructions.
  - `UnaryInstruction` / `UnaryOperator` / `FPUnaryOperator`: 1-operand instruction scaffolding, creation helpers, and FP-specific subclassing for `FNeg`.
  - `BinaryOperator` / `FPBinaryOperator`: 2-operand arithmetic/logical operators with factory helpers for FMF, `nsw`, `nuw`, `exact`, and “derived unary” forms like `CreateNeg`/`CreateNot`.
  - `PossiblyDisjointInst`: `or` instruction wrapper using `SubclassOptionalData` bit `IsDisjoint`; marks `or` as add-equivalent when inputs do not overlap.
  - `CastInst`: central cast factory/validation API, including `Create*OrBitCast`, pointer/integer/fp cast helpers, legality checks, no-op checks, and cast-pair elimination queries.
  - `PossiblyNonNegInst`: typed view for `zext`/`uitofp` instructions that can carry the `nneg` property.
  - `CmpInst`: shared compare base with the full `Predicate` enum, predicate transforms (`inverse`, `swapped`, ordered/unordered, strict/non-strict), and result-type creation for scalar/vector compares.
  - `OperandBundleUse`, `OperandBundleDefT`: lightweight vs owning operand-bundle representations.
  - `CallBase`: common call/invoke/callbr abstraction with operand layout, callee access, argument iteration, calling convention, attributes, memory-effects queries, operand-bundle schema, and cloning helpers.
  - `FuncletPadInst`: EH funclet-pad base with parent pad and variadic argument handling.
- Dependencies/configuration:
  - Depends heavily on `Instruction.h`, `Function.h`, `Attributes.h`, `FMF.h`, `CallingConv.h`, `DerivedTypes.h`, `LLVMContext.h`, `OperandTraits.h`, and `Instruction.def`.
  - Uses `DECLARE_TRANSPARENT_OPERAND_ACCESSORS` / `DEFINE_TRANSPARENT_OPERAND_ACCESSORS` and `OperandTraits` specializations to optimize operand access and allocate fixed operand counts via intrusive operand markers.
  - Many non-inline behaviors are only declared with `LLVM_ABI`; semantics visible here are interface-level, not implementation-level.
- Integration role:
  - This header is where most LLVM IR transformations interact with typed instruction APIs instead of raw `Instruction`.
  - `Instruction.def` is included multiple times to auto-generate per-op helpers such as `CreateAdd`, `CreateFNeg`, etc.
  - `CallBase` is a central integration point between IR, attributes, calling conventions, operand bundles, and memory-effect modeling.
- Risks:
  - Many invariants are implicit: `PossiblyDisjointInst` only makes sense for `Or`; `PossiblyNonNegInst` only for `ZExt`/`UIToFP`; `CallBase` assumes a strict operand layout.
  - Several APIs fall back to callee attributes when direct callsite attributes are absent; consumers must remember the distinction between “present on call” and “implied by callee”.
  - Operand-bundle access has preconditions (`count < 2` for singleton lookup, valid bundle operand indices, no hung-off operands support).
  - `mutateFunctionType`/`setCalledFunction` can desynchronize expectations if return types or signatures are mishandled.
- Study notes:
  - Read `UnaryOperator`/`BinaryOperator` as typed factories plus flag propagation helpers.
  - `CmpInst::Predicate` is a key IR normalization surface; many transforms depend on swap/invert/strictness conversions.
  - `CallBase` is worth studying as a memory layout API: arguments, bundle operands, subclass extras, then callee.
