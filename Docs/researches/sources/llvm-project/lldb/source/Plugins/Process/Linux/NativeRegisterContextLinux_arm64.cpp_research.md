# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/NativeRegisterContextLinux_arm64.cpp

## Purpose
This implementation provides LLDB's native Linux register context for AArch64 targets, including classic GPR/FPR access and modern architectural extensions such as SVE, SSVE, SME ZA/ZT, MTE control, TLS registers, pointer-authentication masks, FPMR, POE, and GCS. It is the runtime half of the arm64 Linux register-context class and translates LLDB register operations into Linux `ptrace` regset reads and writes.

## Important APIs/data structures
Key entry points are `NativeRegisterContextLinux::CreateHostNativeRegisterContextLinux`, `DetermineArchitecture`, `ReadRegister`, `WriteRegister`, `ReadAllRegisterValues`, `WriteAllRegisterValues`, `InvalidateAllRegisters`, `GetExpeditedRegisters`, and `GetMemoryTaggingDetails`. The file works with `RegisterInfoPOSIX_arm64`, `SVEState`, `sve::user_sve_header`, `sve::user_za_header`, `user_pt_regs`, and per-feature buffers owned by the header. It defines fallback `NT_ARM_*` constants for kernels whose headers are older than LLDB's supported feature set.

## Control flow
Creation first handles 32-bit ARM compatibility, then probes target regsets with `PTRACE_GETREGSET` to decide which optional register sets the `RegisterInfoPOSIX_arm64` instance should expose. Single-register reads classify the LLDB register number into GPR, FPR/FPSIMD, SVE/SSVE, TLS, MTE, SME, FPMR, POE, or GCS paths, lazily read the corresponding regset, compute the feature-specific offset, and copy into `RegisterValue`. Writes perform a read-modify-write for the relevant buffer and then flush the matching regset. Whole-context save/restore serializes register-set tagged chunks rather than assuming one fixed layout, because arm64 optional feature state is dynamic.

## Dependencies
The file depends on `NativeProcessLinux::PtraceWrapper`, `NativeRegisterContextLinux_arm64dbreg`, `RegisterInfoPOSIX_arm64`, `LinuxPTraceDefines_arm64sve`, `MemoryTagManagerAArch64MTE`, `Procfs`, `HostInfo`, and Linux `elf.h`, `asm/ptrace.h`, and `sys/uio.h` regset ABI definitions.

## Integration points
`NativeThreadLinux` owns instances of this class through `NativeRegisterContextLinux::CreateHostNativeRegisterContextLinux`. Hardware break/watchpoint support is delegated through `NativeRegisterContextDBReg_arm64` and the shared arm64 dbreg helper. Memory tagging support returns `MemoryTaggingDetails` using `PTRACE_PEEKMTETAGS` and `PTRACE_POKEMTETAGS`, connecting this context to process memory-tag operations.

## Risks
The highest-risk areas are dynamic register sizing, especially SVE/SSVE vector length changes and SME ZA payload size, and restore ordering, where writes can change streaming mode or ZA state. Optional features are probed at runtime, so old kernels, partial hardware support, or failed `ptrace` regsets must leave the register interface consistent. GCS writes are constrained because ptrace cannot enable GCS, only disable or update permitted state.

## Test/build signals
Build coverage depends on AArch64 Linux compilation because the whole file is guarded by `__arm64__` or `__aarch64__`. Useful behavioral signals are LLDB native register read/write tests for GPR/FPR, SVE vector-length tests, SME ZA/ZT tests, MTE register and tag tests, hardware watchpoint tests, and save/restore tests across inferior calls.
