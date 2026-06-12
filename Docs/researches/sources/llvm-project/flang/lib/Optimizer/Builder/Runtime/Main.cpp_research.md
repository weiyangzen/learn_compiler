# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Main.cpp

## Purpose

This file generates the C `main` wrapper for a lowered Fortran main program. The wrapper initializes the Fortran runtime, optionally initializes CUDA and coarray/MIF state, calls `_QQmain`, finalizes the runtime, and returns zero.

## Important APIs/data structures

The exported API is `fir::runtime::genMain`. It receives environment defaults plus `initCuda` and `initCoarrayEnv` flags. It creates declarations for `ProgramStart`, `ProgramEndStatement`, `main`, `_QQmain`, and optionally `CUFInit`.

The generated `main` has signature `int main(int argc, char **argv, char **envp)` using the builder's default integer type and LLVM opaque pointer type.

## Control flow

The function creates runtime and entry-point declarations, marks `main` public, inserts an entry block, and emits straight-line startup code. It creates environment default data with `genEnvironmentDefaults`, appends that pointer to `argc`, `argv`, and `envp`, calls `ProgramStart`, optionally calls CUDA initialization, optionally emits `mif::InitOp`, calls `_QQmain`, creates integer zero, calls `ProgramEndStatement`, and returns zero.

## Dependencies

The file depends on environment-default lowering, FIR builder and type support, runtime environment-default and RT builder helpers, FIR ops/types, MIF ops, CUDA runtime initialization names, runtime main/stop headers, and box value support.

## Integration points

Program lowering calls this helper for the compilation unit that owns the Fortran main program. It ties together environment defaults, runtime startup/shutdown, CUDA initialization, coarray/MIF initialization, and the generated `_QQmain` body.

## Risks

Startup order matters: environment defaults must be available before `ProgramStart`, CUDA initialization must occur before program execution when requested, and runtime finalization must run after `_QQmain`. Multiple generated `main` functions across separately compiled units would be invalid, so callers must invoke this only for the main program. Signature changes in runtime startup/shutdown routines would require updates here.

## Test/build signals

Tests should check generated `main` IR with and without environment defaults, CUDA initialization, and coarray/MIF initialization. Build signals include symbol visibility for public `main`, correct calls to `_QQmain`, `ProgramStart`, `ProgramEndStatement`, and verifier acceptance of the entry block and return type.
