# Research: sources/llvm-project/flang/lib/Optimizer/Builder/LowLevelIntrinsics.cpp

## Purpose

This file centralizes FIR builder declarations for low-level external entry points that are not Fortran runtime descriptors themselves. It creates MLIR `func.func` declarations for C library calls and LLVM intrinsics used by later lowering stages, including memory reallocation, floating-point rounding control, trampoline setup, and floating-point exception operations.

## Important APIs/data structures

The public API is a set of `fir::factory::get...` functions returning `mlir::func::FuncOp`. Each helper uses `fir::FirOpBuilder` to construct argument/result types and `builder.createFunction` to insert or find a declaration. Important entry points are `getRealloc`, `getLlvmGetRounding`, `getLlvmSetRounding`, `getLlvmInitTrampoline`, `getLlvmAdjustTrampoline`, and the `fe*` exception helpers.

Types are built directly from MLIR/FIR primitives: `fir.ref<i8>` as a byte pointer, `i64` for allocation size, and `i32` for floating-point environment masks and return codes.

## Control flow

Every function follows the same straight-line pattern: compute one or more MLIR types, build an `mlir::FunctionType`, and call `builder.createFunction` with a fixed external name. There are no branches or local state. The caller is responsible for emitting the actual `fir::CallOp` after obtaining the declaration.

## Dependencies

The file depends only on `flang/Optimizer/Builder/LowLevelIntrinsics.h` and `FIRBuilder.h`. It relies on `FirOpBuilder` type factories and function declaration creation, not on runtime `RTBuilder` key machinery.

## Integration points

Floating-point exception wrappers in runtime-building code can use these declarations when lowering IEEE support. Trampoline lowering can use the LLVM trampoline declarations. Allocation utilities can call `realloc`. Because the names are literal ABI names such as `llvm.get.rounding`, `feclearexcept`, and `realloc`, downstream conversion and linking expect these declarations to match LLVM/libc conventions.

## Risks

The main risk is ABI signature drift. A wrong integer width, pointer type, or result type will produce invalid calls later in lowering or at LLVM IR translation time. The file also assumes the target platform exposes the listed C floating-point environment routines; target-specific alternatives are intentionally excluded by the file comment.

## Test/build signals

Useful signals are compile-time checks of call lowering that references these helpers, MLIR verification of the generated `func.func` types, and LLVM translation tests that expect the exact external symbol names. Runtime-sensitive validation should include IEEE exception/rounding tests and trampoline tests on targets that support those paths.
