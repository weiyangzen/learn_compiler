# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_arm64.h

## Purpose
This header declares the AArch64 Linux native register-context class used by lldb-server and local Linux debugging. It defines the public register API, the protected base-class hooks for GPR/FPR access, and the private cached state needed for optional arm64 regsets.

## Important APIs/data structures
`NativeRegisterContextLinux_arm64` derives from both `NativeRegisterContextLinux` and `NativeRegisterContextDBReg_arm64`. Public overrides include register-set enumeration, individual and all-register read/write, cache invalidation, expedited register selection, dynamic-offset reporting, and memory-tagging detail discovery. Private storage includes `user_pt_regs m_gpr_arm64`, `RegisterInfoPOSIX_arm64::FPU m_fpr`, SVE and ZA headers/payloads, PAC masks, MTE control, TLS, SME pseudo registers, ZT, FPMR, POE, and GCS structs.

## Control flow
The header separates the uniform LLDB register-context interface from feature-specific helpers such as `ReadAllSVE`, `WriteAllSVE`, `ReadZAHeader`, `ReadZA`, `WriteZA`, `ReadMTEControl`, `ReadTLS`, `ReadFPMR`, `ReadPOE`, and `ReadGCS`. Validity flags gate lazy loading in the implementation, and helper accessors expose buffer pointers and sizes for generic copy and regset operations.

## Dependencies
It depends on `NativeRegisterContextLinux`, `LinuxPTraceDefines_arm64sve`, `NativeRegisterContextDBReg_arm64`, `RegisterInfoPOSIX_arm64`, and `<asm/ptrace.h>`. These dependencies tie the class simultaneously to LLDB's register metadata model and the Linux kernel's arm64 ptrace ABI.

## Integration points
The class is instantiated by the architecture-specific factory in the `.cpp` file and then returned through `NativeThreadLinux::GetRegisterContext`. It supplies hardware debug hooks to the arm64 DBReg mixin and memory-tagging hooks to the Linux process layer.

## Risks
Most members mirror kernel regset payloads, so field sizes and alignment must remain ABI-compatible. `RegisterOffsetIsDynamic()` is always true, reflecting that offsets can depend on runtime feature and vector-length state. Header changes can easily desynchronize with `RegisterInfoPOSIX_arm64` if new pseudo or optional registers are added without matching offset and validity handling.

## Test/build signals
This header builds only on arm64/aarch64 hosts. Compile failures around unknown structs or constants usually signal kernel-header drift. Runtime validation should cover dynamic SVE/SME layouts, hardware break/watchpoint setup, and memory-tagging capability exposure.
