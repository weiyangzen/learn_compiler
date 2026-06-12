# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/arm64/DNBArchImplARM64.cpp

## Purpose
`DNBArchImplARM64.cpp` implements debugserver's ARM64 architecture plugin. It handles ARM64/ARM64_32 registration, register metadata, Mach thread-state reads/writes, pointer-authenticated PC/SP/LR/FP handling, single stepping, hardware breakpoints/watchpoints, SVE/SME state, and register-context save/restore.

## Important APIs and Data Structures
The implementation centers on `DNBArchMachARM64`. Important state includes `m_state.context` for GPR/VFP/SVE/SME/EXC data, `m_state.dbg` for debug registers, `m_disabled_watchpoints`, `m_disabled_breakpoints`, `m_watchpoint_*` resume bookkeeping, and `m_saved_register_states`. Static register-info vectors are initialized once for VFP, SVE, SME, and register-set tables. `LoHi[16]` links logical watchpoints that require two hardware slots.

## Control Flow
`Initialize` registers the plugin. `GetGPRState`, `GetVFPState`, `GetEXCState`, `GetDBGState`, `GetSVEState`, and `GetSMEState` lazily read Mach thread-state flavors and cache per-set errors. Matching `Set*State` methods write them back and invalidate cached reads. `GetRegisterValue` and `SetRegisterValue` map generic/debugserver register numbers to concrete sets and copy values from/to cached context before calling `SetRegisterState`. `ThreadWillResume` enables hardware single-step for stepping and temporarily disables a hit watchpoint so the instruction can complete. `ThreadDidStop` invalidates cached registers, clears single-step state, and re-enables temporarily disabled watchpoints. Watchpoint setup aligns user ranges into BAS or MASK hardware encodings, splitting across two slots when needed.

## Dependencies
The file depends on `DNBArchImplARM64.h`, `DNB`, `DNBBreakpoint`, `DNBLog`, `DNBRegisterInfo`, `MachProcess`, `MachThread`, Mach thread-state APIs, `sysctlbyname`, and optional pointer-authentication support. SME support depends on SDK thread-state definitions or the local fallback header.

## Integration Points
`MachThread` owns an instance through `DNBArchProtocol` and calls it for register access, stepping, stop notifications, and hardware debug resources. `MachThreadList` broadcasts hardware breakpoint/watchpoint actions across threads. Register metadata feeds LLDB remote register packets and generic register mappings.

## Risks
SME/SVE reads can fail outside Streaming SVE Mode and are intentionally ignored in some aggregate paths, so callers must distinguish unsupported/currently-unavailable state from real failures. `SetSMEState` appears to pass `ARM_SME2_STATE` as the count argument for `thread_set_state` of `ARM_SME2_STATE`; the surrounding code suggests `ARM_SME2_STATE_COUNT` was intended. `AlignRequestedWatchpoint` has a duplicated assignment (`aligned_size = aligned_size = ...`) that is harmless but suspicious. The static `LoHi` array is process-global rather than per `DNBArchMachARM64`, so linked watchpoint bookkeeping can be fragile across threads/processes. Several register-context size calculations always include SME2 count bytes when CPUHasSME is true, even though copy/write paths conditionally include ZT0 only when CPUHasSME2 is true.

## Test and Build Signals
Build coverage must include ARM64 Darwin SDKs with and without native SME definitions, plus arm64e pointer-authentication builds. Tests should cover generic register mappings, PC/SP/LR writes on arm64e, full register-context round trips, SVE/SME absence and Streaming SVE Mode behavior, hardware breakpoint resource exhaustion, BAS and MASK watchpoint alignment, split watchpoint hit reporting, and single-step re-enable after watchpoint hits.
