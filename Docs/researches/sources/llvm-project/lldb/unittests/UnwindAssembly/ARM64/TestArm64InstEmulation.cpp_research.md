# Research: sources/llvm-project/lldb/unittests/UnwindAssembly/ARM64/TestArm64InstEmulation.cpp

## Purpose
This file tests ARM64/AArch64 unwind-plan generation from raw instruction bytes using `UnwindAssemblyInstEmulation`.

## Important APIs/Data Structures
The fixture initializes LLVM targets, `DisassemblerLLVMC`, and `EmulateInstructionARM64`. Each test creates an `ArchSpec`, an `UnwindAssemblyInstEmulation` engine, an `AddressRange`, an `UnwindPlan`, and checks `UnwindPlan::Row` CFA/register locations using ARM64 register enums.

## Control Flow
Tests feed hand-curated instruction byte arrays into `GetNonCallSiteUnwindPlanFromAssembly`, then query rows at specific offsets. Covered scenarios include simple and medium Darwin prologues/epilogues, frameless functions with multiple returns, repeated saves that should not replace original caller-save locations, floating-point double spills, CFA tracking across branches, resetting CFA to SP after FP restore, `str d8` prologue starts, and mid-function epilogues with backward jumps.

## Dependencies
The file depends on the generic instruction-emulation unwind plugin, LLDB address and unwind-plan APIs, `UnwindAssembly`, `ArchSpec`, LLVMC disassembler, ARM64 emulator, ARM64 register enums, LLVM target initialization, and GoogleTest.

## Integration Points
It protects LLDB's ARM64 stack unwinding in functions without compiler-provided unwind metadata, especially optimized code with branches, epilogues, and non-GPR saves.

## Risks
The tests rely on exact instruction encodings and expected row offsets. They also depend on plugin initialization/termination order and LLVM target support.

## Test/Build Signals
Failures indicate broken ARM64 instruction decoding, CFA state tracking, callee-saved register location tracking, epilogue recognition, or branch-state propagation in unwind-plan synthesis.
