# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Numeric.cpp

## Purpose

`Numeric.cpp` lowers selected scalar numeric inquiry and elemental intrinsics to Fortran runtime calls. It is a FIR builder-side adapter: callers pass MLIR/FIR values and result types, and the file chooses the matching runtime entry point, converts arguments to the declared runtime signature, emits a `fir.call`, and returns the result value.

## Important APIs and Data Structures

- Public builders include `fir::runtime::genExponent`, `genFraction`, `genMod`, `genModulo`, `genNearest`, `genRRSpacing`, `genErfcScaled`, `genScale`, `genSelectedCharKind`, `genSelectedIntKind`, `genSelectedLogicalKind`, `genSelectedRealKind`, `genSetExponent`, and `genSpacing`.
- The file defines many `Forced*` structs such as `ForcedErfcScaled10`, `ForcedExponent16_8`, `ForcedMod10`, and `ForcedSpacing16`. Each exposes a runtime symbol name and `FuncTypeBuilderFunc` for real*10/real*16 signatures that may not be visible through the normal runtime header path on every build host.
- Data is represented as `mlir::Value`, `mlir::Type`, `mlir::FunctionType`, `mlir::func::FuncOp`, FIR references, and scalar MLIR float/integer types.

## Control Flow

Most functions follow a common dispatch pattern. They inspect the operand type, select a runtime function via `getRuntimeFunc<mkRTKey(...)>` or a forced signature struct, build arguments with `createArguments` or explicit `builder.createConvert`, then emit `fir::CallOp::create`. Unsupported types call `fir::intrinsicTypeTODO`, while mismatched real argument types in `MOD` and `MODULO` call `emitFatalError`.

The `SELECTED_*_KIND` builders additionally derive source file and line values from the MLIR location and compute kind arguments from referenced operand element widths. `genSpacing` handles f16 and bf16 through runtime variants that compute through f32 and converts the result back to the original float type.

## Dependencies

The file depends on `Numeric.h`, FIR builder utilities, character/location helpers, `RTBuilder.h`, optimizer support utilities, and runtime declarations from `flang/Runtime/numeric.h`. It also uses MLIR func operations and FIR reference/type helpers.

## Integration Points

Intrinsic lowering code calls these helpers when an intrinsic is not inlined directly into FIR/math operations. The generated calls must match runtime symbols declared in `flang/Runtime/numeric.h` and symbol names produced by `RTNAME`. Location-to-file/line helpers integrate runtime diagnostics for invalid arguments such as real modulo edge cases and selected-kind failures.

## Risks

The main risks are signature drift between the forced type models and the runtime ABI, incorrect source-line argument index selection, and incomplete type dispatch for non-default floating kinds. `MODULO` is noted as normally lowered elsewhere, so new callers must avoid routing common types through this path unless the runtime implementation is intended. f16/bf16 spacing currently relies on widening, which may not exactly match a native runtime implementation if one becomes available.

## Test and Build Signals

Build signals include successful compilation on targets with and without long-double/quad runtime declarations and no unresolved runtime symbols for selected numeric intrinsics. Test signals include FIR/HLFIR intrinsic lowering checks that verify the selected runtime symbol per type, execution tests for `EXPONENT`, `FRACTION`, `MOD`, `MODULO`, `NEAREST`, `SPACING`, and `SELECTED_*_KIND`, and cross-compilation coverage for real*10 and real*16 paths.
