# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeFloatTypes.cpp

Source group: `group-006306-94811f1469a5`
Grouped report: `Docs/researches/groups/group-006306-94811f1469a5_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeFloatTypes.cpp`
Purpose: implements `DAGTypeLegalizer` handling for illegal floating-point types in SelectionDAG legalization. The visible code covers three main strategies: softening float values into same-width integers, expanding wide floats into smaller halves (notably `ppcf128` into two `f64`-sized pieces), and soft-promoting half-precision types (`f16`/`bf16`) through larger/legal FP representations or integer bit patterns.

Important symbols and structure:
- `GetFPLibCall(...)`: local type-to-libcall selector for `f32`/`f64`/`f80`/`f128`/`ppcf128`; central to most libcall-based lowering.
- Result legalization entrypoints:
  - `SoftenFloatResult`, `ExpandFloatResult`, `SoftPromoteHalfResult`
- Operand legalization entrypoints:
  - `SoftenFloatOperand`, `ExpandFloatOperand`, `SoftPromoteHalfOperand`
- Common helpers:
  - `SoftenFloatRes_Unary`, `SoftenFloatRes_Binary`, `ExpandFloatRes_Unary`, `ExpandFloatRes_Binary`
  - `FloatExpandSetCCOperands` for `ppcf128` comparisons
  - `findFPToIntLibcall` for choosing promoted FP-to-int libcalls
  - `GetPromotionOpcode` / `GetPromotionOpcodeStrict` for `f16`/`bf16` conversion node selection
  - `BitcastToInt_ATOMIC_SWAP` for integerized atomic float swap
- State mutation APIs used throughout:
  - `SetSoftenedFloat`, `GetSoftenedFloat`
  - `SetExpandedFloat`, `GetExpandedFloat`
  - `SetSoftPromotedHalf`, `GetSoftPromotedHalf`
  - `ReplaceValueWith` for chain/result rewiring

Dependencies and external contracts:
- Heavy reliance on `TargetLowering`/`TLI`:
  - `getTypeToTransformTo`
  - `makeLibCall`
  - `createSelectForFMINNUM_FMAXNUM`
  - `softenSetCCOperands`
  - `expandVecReduce`, `expandVecReduceSeq`
  - `expandMultipleResultFPLibCall`
  - `expandFP_TO_INT_SAT`
  - `isFMAFasterThanFMulAndFAdd`
- DAG construction/manipulation via `SelectionDAG`: `getNode`, `getLoad`, `getAtomic`, `getStore`, `getVAArg`, `CreateStackTemporary`, `UpdateNodeOperands`, etc.
- Target/runtime ABI assumptions show up in:
  - `RTLIB::*` libcall availability and signatures
  - `DAG.getLibInfo().getIntSize()` checks for `powi`, `frexp`
  - endian-sensitive `ppcf128` constant handling
  - strict FP chain threading via extra `MVT::Other` results

Integration role:
- This file is on the legalize-types path between IR lowering and target instruction selection. It converts unsupported FP operations into legal DAG forms while preserving target ABI/runtime conventions.
- Scalar math ops mostly lower through libcalls when exact legal hardware support is unavailable.
- Memory/atomic nodes are rewritten to equivalent integer operations or widened/narrowed loads/stores.
- Multi-result FP nodes such as `FSINCOS`, `FMODF`, `FFREXP` are handled with stack temporaries/libcall expansion and explicit result registration.
- `ppcf128` receives custom split logic, especially for compare semantics, constants, `fabs`, `freeze`, and integer conversions.

Risks and edge cases visible in code:
- Many unsupported paths still hard-fail with `report_fatal_error` or `emitError` plus poison, so legality depends on upstream target/runtime coverage.
- Strict-FP support is incomplete in spots:
  - `FFREXP`: `"strictfp not implemented"`
  - `SoftenFloatRes_UnaryWithTwoFPResults`: strict not implemented
  - TODO in `SoftenFloatRes_FP_EXTEND` for strict `bf16`
  - `ExpandFloatRes_UnaryWithTwoFPResults`: strict not implemented
- `ppcf128` behavior is fragile and highly special-cased:
  - big-endian constant word swap
  - compare lowering in `FloatExpandSetCCOperands`
  - `AssertNoFPClass` expansion currently drops semantics for halves (`TODO`)
- Integer-size ABI mismatches for `powi`/`frexp` are rejected explicitly; this code assumes libcall exponent/result auxiliary types match `sizeof(int)`.
- `SoftPromoteHalfRes_FMAD` deliberately promotes `f16` FMA through `f64` to avoid double rounding; changing that path would risk numerical regressions.
- Atomic support is partial:
  - extending atomic load softening is fatal
  - atomic store paths assume non-truncating / exact-width cases

Study notes:
- The main pattern is: inspect opcode, choose between direct DAG rewrites for bit-manipulable cases (`fabs`, `fneg`, `copysign`, loads/stores) and `RTLIB` calls for arithmetic/transcendentals.
- Strict vs non-strict handling is pervasive; look for operand offset `1` and chain replacement to understand control/dataflow preservation.
- `f16`/`bf16` legalization is split between “soften to integer bits” and “promote to larger FP type then round/bitcast back”; the conversion-node helpers define that policy.
- `ppcf128` expansion is logically separate from softening: it preserves FP operations on halves rather than converting to integer bit patterns.
- For future changes, the duplicated unary/binary libcall scaffolding and local `GetFPLibCall` are obvious consolidation points.
