# Research: sources/llvm-project/libunwind/src/UnwindRegistersSave.S

## Purpose

`UnwindRegistersSave.S` implements `__unw_getcontext`, the primitive that snapshots the current thread register state into `unw_context_t`. It is the assembly entry point used to seed a local unwind cursor from the current execution point.

## Important APIs and Data Structures

The main exported API is `__unw_getcontext`, with weak/public aliases supplied by `assembly.h`. The saved data layout is the architecture-specific `unw_context_t` consumed by `Registers_*` classes. ARM additionally defines VFP/iWMMX save helpers, and AArch64 defines `__libunwind_Registers_arm64_za_disable` for SME ZA lazy-save cleanup during unwinding.

## Control Flow

The file selects one target block at preprocessing time. Each block stores general registers, stack pointer adjusted to the call-site view, program counter/return address, and optional floating-point/vector state into the context buffer, then returns `UNW_ESUCCESS`. Some ABIs have special handling: Win64 x86_64 saves XMM state, AIX PowerPC uses descriptor symbols, ARM EHABI demand-saves VFP state, and AArch64 signs or strips return addresses when pointer authentication is active.

## Dependencies

The file includes `assembly.h` and relies on ABI register numbering and offsets matching libunwind's public context layout. It depends on feature macros for MIPS ABI, PowerPC VSX/Altivec, ARM floating point, RISC-V XLEN/FLEN, AArch64 pointer authentication, SME, execute-only sections, and wasm exclusion.

## Integration Points

`libunwind_ext.h` declares `__unw_getcontext`; tests and public callers use `unw_getcontext`, which aliases this implementation. `__unw_init_local` in `libunwind.cpp` interprets the saved context through `Registers_*` and builds a cursor for walking.

## Risks

Context slot layout mismatches cause silent bad unwinds. Saving the return address or stack pointer from the wrong point changes the perceived top frame. Optional vector state can be large and ABI-sensitive. AArch64 SME and pointer-authentication code must be kept compatible with hardware feature availability and compiler support.

## Test and Build Signals

`unw_getcontext.pass.cpp` directly checks success. Broader signals include all backtrace tests, `libunwind_01.pass.cpp`, forced-unwind tests, AArch64 VG/ZA tests, RISC-V scalable-vector tests, and successful assembly across target triples.
