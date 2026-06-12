# Research: sources/llvm-project/flang/include/flang/Lower/CustomIntrinsicCall.h

## Purpose
This header declares a custom intrinsic lowering framework for intrinsics whose optional arguments require control-flow-sensitive handling that generic intrinsic lowering cannot safely express.

## Important APIs/Data Structures
APIs include `intrinsicRequiresCustomOptionalHandling`, `prepareCustomIntrinsicArgument`, `lowerCustomIntrinsic`, and a deprecated `genIntrinsicCall` overload with `StatementContext`. Callback aliases include `OperandPrepare`, `OperandPrepareAs`, `OperandPresent`, and `OperandGetter`.

## Control Flow
Callers first ask whether a specific intrinsic call requires custom optional handling. `prepareCustomIntrinsicArgument()` walks actual arguments and invokes preparation callbacks differently for dynamically optional versus normal arguments. Later, `lowerCustomIntrinsic()` uses presence checks and operand getters to emit the intrinsic call only dereferencing optional arguments in regions where presence has been verified.

## Dependencies
The header depends on `AbstractConverter`, optimizer intrinsic call utilities, functional callbacks, optional, evaluate procedure refs/specific intrinsics, FIR builder, MLIR values/types, and statement contexts.

## Integration Points
Expression/call lowering uses this framework for selected intrinsics with optional pointer, allocatable, or `OPTIONAL` dummy arguments. It complements the generic `IntrinsicCall.cpp` path and must interoperate with elemental intrinsic loop generation supplied by the caller.

## Risks
The framework relies on caller-provided callbacks obeying preparation/getter contracts. Elemental behavior is not generated here; calling it outside the correct loop nest produces wrong results. The deprecated `genIntrinsicCall` overload should not be used for new code.

## Test/Build Signals
Tests should cover intrinsics with statically absent, statically present, and dynamically optional arguments; elemental custom intrinsics; safe dereference regions; and equivalence with generic intrinsic lowering for noncustom cases.
