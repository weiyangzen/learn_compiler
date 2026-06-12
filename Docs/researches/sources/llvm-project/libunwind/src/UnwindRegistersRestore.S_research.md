# Research: sources/llvm-project/libunwind/src/UnwindRegistersRestore.S

## Purpose

`UnwindRegistersRestore.S` contains the architecture-specific register restoration and jump routines used when libunwind resumes execution at an unwind cursor. It is the low-level counterpart to the C++ `Registers_*::jumpto()` methods and finalizes non-local control transfer after higher-level unwinding has computed a target register state.

## Important APIs and Data Structures

The file exports mangled `libunwind::Registers_*::jumpto()` routines for x86, PowerPC, AArch64, ARM, OR1K, Hexagon, MIPS, SPARC, RISC-V, s390x, and LoongArch variants. ARM also exposes helpers for restoring VFP and iWMMX state. AArch64 uses `__libunwind_Registers_arm64_jumpto` and accounts for pointer authentication and guarded control stack when enabled.

## Control Flow

Each architecture block loads saved register slots from the `Registers_*` object, restores special registers such as PC/LR/SP last, and then branches to the recovered program counter. Many blocks intentionally delay restoring the argument register holding the state pointer until all memory reads are complete. PowerPC and ARM include separate paths for floating-point/vector state, and AArch64 performs stack shadow/return-address handling before the final branch.

## Dependencies

The assembly depends on `assembly.h` for symbol, visibility, section, and platform feature macros. It is tightly coupled to register layout constants in `Registers.hpp` and to compile-time target macros such as `_AIX`, `__ARM_FEATURE_GCS_DEFAULT`, `__has_feature(ptrauth_calls)`, floating-point feature macros, and object-format conventions.

## Integration Points

`libunwind.cpp` eventually calls `AbstractUnwindCursor::jumpto()`, which dispatches to the architecture register class and reaches these assembly routines. Exception phase two, forced unwinding, `unw_resume`, and language runtimes depend on these routines restoring the exact ABI-visible state.

## Risks

Any slot offset drift between this file and `Registers.hpp` corrupts resumed execution. Restoring SP or the base pointer too early can make later loads read from the wrong stack. Pointer-authentication, CET/GCS, vector, and AIX traceback/table-of-contents rules are target-specific and easy to break with generic edits. Missing feature guards can make one architecture's assembler reject another architecture's source.

## Test and Build Signals

Build coverage comes from assembling libunwind for each supported target. Runtime signals include `unw_resume.pass.cpp`, signal unwinding tests, AArch64 ZA/GCS-sensitive paths, floating-register tests, and architecture CI that exercises resume after exception handling.
