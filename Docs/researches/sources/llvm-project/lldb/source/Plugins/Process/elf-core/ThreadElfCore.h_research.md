# Research: sources/llvm-project/lldb/source/Plugins/Process/elf-core/ThreadElfCore.h

## Purpose

`ThreadElfCore.h` declares the ELF core thread model and the Linux core-note structures used by LLDB's ELF core process plugin. It defines the data handed from core-note parsing into a thread, the on-disk-compatible `PRSTATUS`/`PRPSINFO` abstractions, and the `ThreadElfCore` overrides that integrate core-file threads with LLDB's generic thread/register/stop-info APIs.

## Important APIs/data structures

- `compat_timeval`: an aligned 64-bit seconds/useconds pair used inside Linux note structures.
- `ELFLinuxPrStatus`: normalized representation of Linux `NT_PRSTATUS`, including signal fields, process ids, pending/held signal masks, and CPU time fields.
- `ELFLinuxPrPsInfo`: normalized representation of Linux `NT_PRPSINFO`, including process state, credentials, ids, executable name, and command-line arguments.
- `ThreadData`: transfer object containing `gpregset`, supplemental `CoreNote` entries, `tid`, thread name, optional raw siginfo bytes, `prstatus_sig`, and fallback `signo`.
- `ThreadElfCore`: `lldb_private::Thread` subclass with overrides for state refresh, register-context creation, name access, siginfo access, and stop-info calculation.

## Control flow

The header establishes a two-stage flow. Core parsing code fills `ThreadData`; `ThreadElfCore.cpp` consumes it to construct a thread and register context. The note structures provide both parse and populate entry points, so the same abstractions support reading existing core notes and synthesizing note data from live `Process`/`Thread` objects.

`ThreadElfCore` exposes frame-zero register context creation through `CreateRegisterContextForFrame`, while `GetRegisterContext` returns the cached active context. `CalculateStopInfo` is protected because it participates in the generic `Thread` stop-info computation path rather than being called directly by core parsing code.

## Dependencies

The declarations depend on the ELF core plugin's `RegisterUtilities.h` for `CoreNote`, LLDB's `Thread`, `Platform`, `DataExtractor`, and `ValueObject` headers, LLVM `DenseMap`, and standard optional/string/vector storage. The header forward-declares `ProcessInstanceInfo` to avoid pulling the full process-info definition into every includer.

## Integration points

`ThreadData` is the main integration contract between `ProcessElfCore` note parsing and `ThreadElfCore` construction. `ELFLinuxPrStatus::Populate` accepts an `lldb::ThreadSP`, while `ELFLinuxPrPsInfo::Populate` accepts either `ProcessSP` or a `ProcessInstanceInfo` plus state, making the structures useful to code that exports core-like metadata. `ThreadElfCore::ThreadIDIsValid` defines the plugin's local thread-id validity rule: thread id zero is invalid.

## Risks

The static assertions lock the host-side normalized structure sizes at 112 bytes for `ELFLinuxPrStatus` and 136 bytes for `ELFLinuxPrPsInfo`; any field or alignment change is build-breaking by design. `llvm::StringRef siginfo_bytes` in `ThreadData` and `ThreadElfCore` is non-owning, so the source storage lifetime must outlive the thread object or be backed by stable core-note storage. The note comments make clear that 32-bit layouts differ from these normalized structures, so callers must use `GetSize`/`Parse` rather than copying raw bytes directly.

## Test/build signals

Compilation verifies the structural static assertions and method declarations against the implementation. Tests should validate thread-name getters/setters, thread-id validity, siginfo-present versus siginfo-absent paths, and the 32-bit/64-bit note sizes returned by the note structures for representative `ArchSpec` values. Any new architecture support should add parser/build coverage proving the declared note-size and register-context contracts remain consistent.
