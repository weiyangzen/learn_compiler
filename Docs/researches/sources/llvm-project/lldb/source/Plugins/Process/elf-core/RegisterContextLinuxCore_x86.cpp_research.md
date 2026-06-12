# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/RegisterContextLinuxCore_x86.cpp

## Purpose
Defines Linux-specific register-set presentation for x86 and x86-64 ELF core files. It extends the generic POSIX x86 core register context with Linux register set arrays and register-info selection.

## Important APIs and Data Structures
Important data includes register-number arrays for i386 GPR, FPU, AVX, x86-64 GPR, x86-64 FPU, and x86-64 AVX, plus `g_reg_sets_i386` and `g_reg_sets_x86_64`. Methods are the constructor, `GetRegisterSet`, and `GetRegInfo`.

## Control flow
Construction delegates raw note extraction to `RegisterContextCorePOSIX_x86`. `GetRegisterSet` checks availability and selects i386 or x86-64 register set arrays based on target architecture. `GetRegInfo` requests shared x86 register metadata with base registers enabled.

## Dependencies
This file depends on `RegisterContextPOSIXCore_x86`, `RegisterUtilities`, LLDB thread/data/register utilities, and x86 register constants from process utility headers.

## Integration points
It is used by ELF-core thread register context creation for Linux x86-family cores. The register sets exposed here drive `register read` grouping and availability in LLDB.

## Risks
Register arrays must match the utility register-info counts; static assertions catch count drift but not semantic ordering errors. Only x86 and x86-64 are handled; any other architecture reaching this class asserts.

## Test/Build Signals
Linux i386 and x86-64 core tests should validate GPR, FPU, and AVX set availability and register values. Static assertions provide build-time count checks.
