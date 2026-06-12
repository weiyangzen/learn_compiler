# Research: sources/llvm-project/flang/include/flang/Optimizer/CodeGen/CMakeLists.txt

## Purpose

This CMake file generates the public CodeGen pass declaration include from `CGPasses.td`.

## Important APIs and Data Structures

It sets `LLVM_TARGET_DEFINITIONS` to `CGPasses.td`, invokes `mlir_tablegen(CGPasses.h.inc -gen-pass-decls -name OptCodeGen)`, and registers `FIROptCodeGenPassIncGen` with `add_public_tablegen_target`.

## Control Flow

During configuration/generation, CMake schedules TableGen to emit `CGPasses.h.inc`; the public target lets other Flang libraries depend on that generated file.

## Dependencies

The file depends on MLIR TableGen CMake macros, `CGPasses.td`, and the surrounding LLVM build setup that provides `add_public_tablegen_target`.

## Integration Points

`CodeGen.h` includes the generated header. CodeGen pass implementation libraries should depend on `FIROptCodeGenPassIncGen` to avoid include ordering races.

## Risks

Incorrect target naming or missing dependency edges can produce intermittent generated-header build failures. Changing the `-name` namespace affects generated symbols used by C++ code.

## Test/Build Signals

Build signals are successful generation of `CGPasses.h.inc`, correct target dependency ordering under parallel builds, and successful compilation of pass registration clients.
