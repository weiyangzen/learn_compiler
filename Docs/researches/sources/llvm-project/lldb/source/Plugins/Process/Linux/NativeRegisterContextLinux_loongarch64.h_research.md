# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_loongarch64.h

## Purpose
This header declares the LoongArch64 Linux native register context. It exposes LLDB's register-context interface and combines it with LoongArch hardware debug-register support.

## Important APIs/data structures
`NativeRegisterContextLinux_loongarch64` derives from `NativeRegisterContextLinux` and `NativeRegisterContextDBReg_loongarch`. Public overrides cover register-set enumeration, individual and all-register access, invalidation, expedited registers, and dynamic register offsets. Protected helpers handle `ReadGPR`, `WriteGPR`, `ReadFPR`, `WriteFPR`, `ReadLSX`, `WriteLSX`, `ReadLASX`, and `WriteLASX`. Private data stores GPR/FPR/LSX/LASX buffers and validity flags.

## Control flow
The class contract is lazy-cache oriented: reads populate one architectural buffer, writes update the buffer and flush it, and invalidation clears all validity flags. Offset helpers convert LLDB register metadata offsets into offsets within FPR, LSX, or LASX storage.

## Dependencies
It depends on `NativeRegisterContextLinux`, `NativeRegisterContextDBReg_loongarch`, `RegisterInfoPOSIX_loongarch64`, and `<asm/ptrace.h>`. The whole header is gated to 64-bit LoongArch builds.

## Integration points
The `.cpp` factory constructs this class for `llvm::Triple::loongarch64`. Thread-level watchpoint and breakpoint operations flow through the inherited DBReg interface and the private hardware-debug overrides declared here.

## Risks
Because `RegisterOffsetIsDynamic()` returns true, clients must not cache fixed offsets across target feature configurations. Adding or removing LoongArch register sets requires synchronized updates to `RegisterInfoPOSIX_loongarch64`, buffer layout, and offset helpers.

## Test/build signals
LoongArch64 compilation validates the header guard and kernel type availability. Runtime tests should cover LSX/LASX optional behavior and hardware-debug slot enumeration.
