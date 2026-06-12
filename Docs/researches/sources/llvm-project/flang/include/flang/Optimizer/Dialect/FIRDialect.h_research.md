# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIRDialect.h

## Purpose

`FIRDialect.h` exposes the generated FIR dialect declaration and declares auxiliary dialect integration hooks for inlining, LLVM IR translation, and temporary array safety models.

## Important APIs and Data Structures

It includes generated `FIRDialect.h.inc` and declares `FIRCodeGenDialect`, `canLegallyInline` overloads, `addFIRInlinerExtension`, `addFIRToLLVMIRExtension`, and `registerFortranTempArrayCopyIsSafeExternalModels`.

## Control Flow

Dialect registration makes FIR available in an MLIR context. Inlining queries call `canLegallyInline`; registry extension functions add interfaces or external models to an MLIR `DialectRegistry`.

## Dependencies

It depends on MLIR dialect declarations, generated FIR dialect headers, and MLIR `IRMapping` forward declaration.

## Integration Points

This is a central include for FIR dialect users. It connects FIR to MLIR inlining, LLVM IR export, and external models for OpenACC/OpenMP temporary array copy safety attributes. It also declares the transient `fircg` dialect.

## Risks

Inlining legality must preserve FIR semantics. Registry extensions must be installed by tools that need inlining or LLVM translation. The FIRCG namespace must remain consistent with TableGen definitions.

## Test/Build Signals

Build signals include generated FIR dialect include availability. Test signals include dialect registration, inliner behavior tests, LLVM IR translation registration tests, and external model registration tests.
