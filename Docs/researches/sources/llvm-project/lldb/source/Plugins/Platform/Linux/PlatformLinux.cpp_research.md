# Research: sources/llvm-project/lldb/source/Plugins/Platform/Linux/PlatformLinux.cpp

## Purpose
This implementation provides LLDB's Linux platform plugin. It handles plugin lifecycle, architecture support, host status, launch resume counts, debug capability, signal trampoline identification and unwind plans, Linux `mmap` arguments, Linux `siginfo_t` modeling, and signal stop descriptions.

## Important APIs/data structures
Key APIs are `CreateInstance`, `Initialize`, `Terminate`, constructor, `GetSupportedArchitectures`, `GetStatus`, `GetResumeCountForLaunchInfo`, `CanDebugProcess`, `CalculateTrapHandlerSymbolNames`, `GetTrapHandlerUnwindPlan`, `GetMmapArgumentList`, `GetSiginfoType`, and `GetStopInfoFromSiginfo`. Helper unwind builders cover AArch64 `__kernel_rt_sigreturn` and RISC-V `__vdso_rt_sigreturn`. `GetDescriptionFromSiginfo` enriches signal descriptions using `LinuxSignals`.

## Control flow
`CreateInstance` selects the plugin when forced or when a valid triple has OS `Linux`, with host-only acceptance of unspecified OS on Linux. Initialization registers `remote-linux` and installs a host platform on non-Android Linux hosts. The constructor records host default and 32-bit architectures for host mode, or a broad remote architecture list for Linux remote mode. Launch resume count increments for debug launches, shell launches, and shells that re-exec. Trap handlers are named, then `GetTrapHandlerUnwindPlan` returns architecture-specific signal-frame unwind plans for AArch64 or RISC-V. `GetSiginfoType` lazily builds a Clang representation, swapping `si_errno` and `si_code` for MIPS and padding 64-bit layouts. `GetStopInfoFromSiginfo` reads `si_signo`/`si_code`, derives extra details for faults, bounds, pid, and uid, then creates signal stop info.

## Dependencies
The file depends on `PlatformLinux.h`, POSIX `uname`, `LinuxSignals`, RISC-V register enums, ARM64 DWARF registers, plugin manager, host info, unwind plans, process/thread/target APIs, value objects, logging, and LLDB status utilities.

## Integration points
It is the base platform for Android. It registers with `PluginManager` as `remote-linux`, delegates supported architectures to `m_remote_platform_sp` when connected, provides `mmap` arguments to remote memory allocation, and supplies siginfo/stop-info support to thread stop reporting.

## Risks
Linux ABI details are hard-coded: mmap flags, MIPS anonymous mapping value, siginfo layouts, and signal-frame offsets. RISC-V unwind register offsets assume the layout described in comments and use LLDB register numbering. Launch resume heuristics depend on shell names and may miss other re-execing shells. The remote architecture list contains `mips64` twice, which is harmless but suggests maintenance risk.

## Test/build signals
Tests should cover triple-based creation, supported arch lists, launch resume counts for debug and shell combinations, mmap flags for MIPS and non-MIPS, trap handler names, AArch64 and RISC-V unwind plan construction, MIPS siginfo field order, and signal stop descriptions for user-sent and fault signals.
