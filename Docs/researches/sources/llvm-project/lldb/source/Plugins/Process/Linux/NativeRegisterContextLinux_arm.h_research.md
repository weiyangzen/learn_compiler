# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_arm.h

## Purpose
Declares the Linux ARM native register-context specialization and its ARM hardware debug register integration.

## Important APIs/data structures
`NativeRegisterContextLinux_arm` derives from `NativeRegisterContextLinux` and `NativeRegisterContextDBReg_arm`. It overrides register-set queries, user register count, single and full register read/write, raw ptrace hooks, GPR/FPR/TLS access, and hardware debug register operations. It stores ARM GPR, FPU, and TLS buffers plus a hardware-debug-info refresh flag.

## Control flow
The declaration separates public LLDB register APIs from protected ptrace buffer operations and private register-class predicates. Register classification uses `IsGPR`, `IsFPR`, and `IsTLS`; FPR byte offsets are derived from register metadata via `CalculateFprOffset`.

## Dependencies
The header depends on the Linux register-context base, ARM debug-register base, `RegisterInfoPOSIX_arm`, LLDB ARM register enums, and the ARM-family preprocessor guard.

## Integration points
`NativeThreadLinux` owns this context on ARM-family Linux builds. `NativeProcessLinux` uses its inherited base capabilities for process operations, and hardware breakpoint/watchpoint requests use the debug-register base class functions implemented here.

## Risks
The same declaration is enabled for `__arm__`, `__arm64__`, and `__aarch64__`, but implementation paths differ by preprocessor branch. Buffer sizes and register-set metadata must stay aligned with `RegisterInfoPOSIX_arm`.

## Test/build signals
Build validation should include ARM-family hosts and confirm required ptrace constants are present or fallback-defined. Runtime signals include correct register-set count, user register count, GPR/FPR/TLS classification, and hardware debug register support.
