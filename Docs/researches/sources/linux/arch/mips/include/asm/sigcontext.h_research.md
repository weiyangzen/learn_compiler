# Research: sources/linux/arch/mips/include/asm/sigcontext.h

## Purpose
This header extends the UAPI MIPS signal-context definitions with the compat `struct sigcontext32` layout used by 64-bit or NABI32 kernels when handling 32-bit user contexts.

## Important APIs/Data Structures
Its primary data structure is `struct sigcontext32`, guarded by `_MIPS_SIM == _MIPS_SIM_ABI64 || _MIPS_SIM == _MIPS_SIM_NABI32`. The structure captures 32 general registers, 32 floating-point registers, program counter, math/FPU state fields, DSP state, multiply/divide hi/lo state, and a few legacy compatibility slots whose comments note repurposed historical meanings.

## Control Flow
The file has no executable logic. Its only control path is compile-time ABI selection: native 32-bit kernels rely on the UAPI header alone, while 64-bit and NABI32 builds also expose the 32-bit signal-frame layout needed for compat signal delivery and return paths.

## Dependencies
The file includes `<uapi/asm/sigcontext.h>` and relies on the UAPI types and any surrounding ABI constants already being defined. It also implicitly depends on exact-width integer types like `__u32` and `__u64` supplied through the included headers.

## Integration Points
Signal delivery, signal return, ptrace-style register save/restore, and compat syscall paths integrate through this structure definition. `asm/signal.h` includes this header directly, which makes it part of the architecture signal ABI surface for in-kernel signal handling code.

## Risks
This is an ABI-locked structure. Field order, sizes, and even legacy placeholder fields matter because userspace signal trampolines and kernel restore paths expect a stable layout. The comments showing historical field reuse highlight compatibility debt: these slots cannot be freely repurposed without risking old ABI assumptions.

## Test/Build Signals
Build signal: successful compilation of native and compat signal code across MIPS ABI variants. Runtime confidence comes from correct signal delivery/return on 32-bit tasks running atop 64-bit kernels, especially preservation of GPR/FPR/DSP state across signal handlers.
