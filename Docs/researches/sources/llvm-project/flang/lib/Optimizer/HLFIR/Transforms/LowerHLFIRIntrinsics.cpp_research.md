# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/LowerHLFIRIntrinsics.cpp

## Purpose

This file implements `LowerHLFIRIntrinsics`, a greedy rewrite pass that lowers HLFIR transformational and character intrinsic operations to FIR intrinsic/runtime call forms. It handles reductions, matrix operations, shifts, reshape, character comparison, trim, and index. The pass intentionally uses pattern rewriting rather than dialect conversion because some lowered intrinsic results lose static expression shape information while remaining valid IR.

## Important APIs/Data Structures

`HlfirIntrinsicConversion<OP>` is the base pattern class. Its `IntrinsicArgument` describes an input value and desired type, `lowerArguments` adapts HLFIR entities according to FIR intrinsic argument lowering rules, and `processReturnValue` converts FIR extended-value results back to HLFIR entities or expressions. `HlfirReductionIntrinsicConversion<OP>` shares lowering for `sum`, `product`, `maxval`, `minval`, `minloc`, `maxloc`, `any`, and `all`. Specialized patterns cover `CountOp`, `MatmulOp`, `DotProductOp`, `TransposeOp`, `MatmulTransposeOp`, `CShiftOp`, `EOShiftOp`, `ReshapeOp`, `CmpCharOp`, `CharTrimOp`, and `IndexOp`.

## Control Flow

Every pattern constructs a `fir::FirOpBuilder`, builds a vector of intrinsic arguments, asks `fir::getIntrinsicArgumentLowering` how each argument should be lowered, calls `fir::genIntrinsicCall` or a dedicated runtime builder such as `fir::runtime::genCharCompare`/`genIndex`, and then passes the result through `processReturnValue`. `lowerArguments` handles value, address, box, and inquired-argument modes, collecting cleanup callbacks for temporaries and inserting those cleanups after the original op. `processReturnValue` casts trivial scalars to the original result type, declares non-trivial results, wraps variables in `hlfir.as_expr` when necessary, removes obsolete destroys for non-expression replacements, and replaces the intrinsic op. The pass applies all patterns greedily at module scope.

## Dependencies

The file depends on FIR builder support, HLFIR tools, FIR intrinsic call generation, FIR runtime character builders, FIR dialect/type/context support, HLFIR dialect and ops, MLIR pass and greedy rewrite infrastructure, and generated HLFIR pass declarations. It relies on intrinsic lowering tables supplied by FIR builder code.

## Integration Points

This pass is a core bridge between HLFIR intrinsic ops and the FIR/runtime intrinsic implementation. It should run before later HLFIR bufferization/conversion steps that expect intrinsic results to be ordinary HLFIR values or expressions. Its return-value processing deliberately keeps HLFIR expression semantics alive for later destroy/bufferization handling.

## Risks

Argument lowering must match runtime signatures exactly, including absent optional arguments, descriptor boxing, inquired arguments, and kind arguments for integer results. Cleanup insertion after the original intrinsic is subtle because lowering may create temporaries. Static shape loss is accepted by using greedy rewrites instead of dialect conversion. Character comparisons and index bypass `genIntrinsicCall`, so their cleanup and result conversion paths must stay consistent with the generic machinery.

## Test/Build Signals

Tests should cover all registered intrinsic families, optional and absent arguments, DIM/MASK/KIND handling, nested intrinsic calls that exercise bounded rewrite recursion, character comparison cleanup, trim result ownership, and INDEX with default `back=false`. Build signals require the FIR intrinsic runtime lowering registry and generated HLFIR op/pass definitions.
