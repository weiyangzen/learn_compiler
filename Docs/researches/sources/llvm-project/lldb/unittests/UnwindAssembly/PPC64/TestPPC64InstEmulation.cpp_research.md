# Research: sources/llvm-project/lldb/unittests/UnwindAssembly/PPC64/TestPPC64InstEmulation.cpp

## Purpose
This file tests PPC64LE unwind-plan synthesis from instruction bytes using LLDB's instruction-emulation unwind plugin.

## Important APIs/Data Structures
The fixture initializes LLVM targets, `DisassemblerLLVMC`, and `EmulateInstructionPPC64`. Tests use `ArchSpec("powerpc64le-linux-gnu")`, `UnwindAssemblyInstEmulation`, `AddressRange`, `UnwindPlan`, `UnwindPlan::Row::AbstractRegisterLocation`, and PPC64LE register enums.

## Control Flow
`TestSimpleFunction` feeds a clang-generated prologue/epilogue and checks CFA transitions through SP and frame pointer, plus saved r31 and LR locations. `TestMediumFunction` covers a larger stack-alignment pattern using r30 as CFA base and verifies restoration to SP after epilogue.

## Dependencies
The file depends on generic instruction-emulation unwind support, LLDB address/unwind APIs, `UnwindAssembly`, `ArchSpec`, LLVMC disassembler, PPC64 emulator, PPC64LE register enums, LLVM target initialization, and GoogleTest.

## Integration Points
It protects PPC64 stack unwinding when LLDB derives unwind rows from executable code rather than debug unwind metadata.

## Risks
The test data is hard-coded instruction bytes with exact row offsets. It assumes PPC64LE register numbering and plugin initialization are stable.

## Test/Build Signals
Failures indicate PPC64 instruction decoding, CFA tracking, saved-register modeling, or epilogue handling changed unexpectedly.
