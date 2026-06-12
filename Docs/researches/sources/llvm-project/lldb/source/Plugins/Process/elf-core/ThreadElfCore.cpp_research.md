# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/ThreadElfCore.cpp

## Purpose

`ThreadElfCore.cpp` implements LLDB's thread representation for ELF core-file debugging. It turns parsed core-note thread data into a `ThreadElfCore`, chooses the correct architecture/OS-specific register context for frame zero, delegates non-zero frames to unwinding, exposes saved `siginfo_t` bytes, calculates stop information, and parses or populates Linux `NT_PRSTATUS` and `NT_PRPSINFO` note payloads.

## Important APIs/data structures

- `ThreadElfCore::ThreadElfCore(Process &, const ThreadData &)`: captures thread id, name, general-purpose register data, core notes, optional siginfo bytes, and fallback signal number from parsed core data.
- `ThreadElfCore::GetRegisterContext()` and `CreateRegisterContextForFrame(StackFrame *)`: lazily build and cache the concrete register context used by LLDB stack/register views.
- `ThreadElfCore::GetSiginfo(size_t)`: returns an owned `MemoryBuffer` copy of saved `NT_SIGINFO` bytes or an error if the core had no siginfo note.
- `ThreadElfCore::CalculateStopInfo()`: asks the platform to interpret siginfo first, then falls back to signal-based stop info.
- `ELFLinuxPrStatus::{GetSize, Parse, Populate}`: handles Linux `NT_PRSTATUS` layout differences and process/thread timing metadata.
- `ELFLinuxPrPsInfo::{GetSize, Parse, Populate}`: handles Linux `NT_PRPSINFO` layout differences and process command/state metadata.
- `compat_timeval` copying helpers preserve Linux core timeval-style fields while populating notes from `ProcessInstanceInfo`.

## Control flow

Construction is a shallow capture of the parsed `ThreadData` fields, except `siginfo_bytes` is moved into the member reference. `RefreshStateAfterStop()` invalidates the current register context so cached register values are refreshed after LLDB observes a stop.

Register context creation is centered on frame zero. The method reads the `ProcessElfCore` architecture, selects a `RegisterInfoInterface` based on OS and machine, and then constructs the matching core register context implementation. AArch64, ARM, LoongArch64, RISC-V 32/64, PowerPC, PPC64LE, s390x, and x86/x86_64 receive specialized handling. Linux x86 uses `RegisterContextLinuxCore_x86`; non-Linux x86 uses the POSIX core context. For non-zero stack frames, the thread asks the unwinder for a frame register context.

Stop-info calculation first obtains the process and its target platform. If the platform can create stop info from the siginfo note, that result is installed. Otherwise, the method uses `m_signo`, but refuses to synthesize stop info when there is neither a signal number nor siginfo bytes.

`ELFLinuxPrStatus::Parse` and `ELFLinuxPrPsInfo::Parse` are field-by-field `DataExtractor` readers. They use target byte order and address size rather than assuming the host layout. Their `Populate` methods invert that flow: they gather `ProcessInstanceInfo` and thread/process state and fill core-note-compatible structures.

## Dependencies

This file depends on LLDB target/runtime primitives (`Thread`, `Process`, `Target`, `Platform`, `StopInfo`, `UnixSignals`, `Unwind`), byte parsing utilities (`DataExtractor`, `Status`, `MemoryBuffer`), and many process-utility register-info classes. It also depends on the local ELF core plugin types in `ProcessElfCore.h`, `ThreadElfCore.h`, and the architecture-specific `RegisterContext*Core*` headers listed in the include block.

## Integration points

`ProcessElfCore` creates `ThreadElfCore` instances from parsed core notes and supplies the target architecture used by `CreateRegisterContextForFrame`. LLDB's generic thread, frame, unwind, and stop-info machinery call the overridden `Thread` methods. Platform plugins can integrate through `GetStopInfoFromSiginfo`, allowing OS-specific `siginfo_t` interpretation without hard-coding all stop reasons here. Core writers or save-core paths can use `ELFLinuxPrStatus::Populate` and `ELFLinuxPrPsInfo::Populate` to synthesize Linux-compatible note records from live process metadata.

## Risks

Register context selection is tightly coupled to LLVM triple OS/machine values and the available register-info classes. Missing or mismatched combinations can hit the unsupported architecture assertion or yield no register context. `ELFLinuxPrPsInfo::GetSize` only returns nonzero sizes for s390x, x86_64, and i386 variants in this file, so other architectures need support elsewhere or will fail PRPSINFO parsing. Field-by-field parsers depend on `DataExtractor` address size being correct; a wrong architecture on the core file can skew all time and pointer-sized fields. `CalculateStopInfo` can create a signal stop with `m_signo == 0` when siginfo bytes are present but the platform does not decode them, so consumers must tolerate platform-dependent stop specificity.

## Test/build signals

Build coverage comes from compiling the ELF core plugin with all included register-context headers available. Behavioral tests should exercise core files across Linux, FreeBSD, NetBSD, and OpenBSD x86 variants plus the architecture-specific direct creation paths for ARM, AArch64, LoongArch, RISC-V, PowerPC, PPC64LE, and s390x. Parser tests should feed 32-bit and 64-bit `NT_PRSTATUS`/`NT_PRPSINFO` note payloads with known endian/address-size settings and verify sizes, ids, times, process names, args, and error messages on truncated data.
