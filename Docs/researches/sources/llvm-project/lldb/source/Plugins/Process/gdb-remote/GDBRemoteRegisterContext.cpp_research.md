# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteRegisterContext.cpp

## Purpose

`GDBRemoteRegisterContext.cpp` implements `GDBRemoteRegisterContext`, the LLDB register-context adapter that reads and writes thread registers through `GDBRemoteCommunicationClient`. It caches remote register bytes locally, supports whole-register-file and per-register packet modes, handles composite/slice registers, and delegates architecture-specific register reconfiguration after writes that change register layout.

## Important APIs and Data Structures

The constructor receives a `ThreadGDBRemote`, frame index, shared dynamic register info, and booleans controlling whether all registers should be read or written at once. It allocates `m_reg_data` as a `DataExtractor` backed by `DataBufferHeap` sized to `GetRegisterDataByteSize`, sets byte order from the process, and sizes `m_reg_valid` to the register count.

Important methods include register metadata accessors, `ReadRegister`, `WriteRegister`, `ReadRegisterBytes`, `WriteRegisterBytes`, `ReadAllRegisterValues`, `WriteAllRegisterValues`, checkpoint-based save/restore, `PrivateSetRegisterValue`, `GetPrimordialRegister`, `SetPrimordialRegister`, `ConvertRegisterKindToRegisterNumber`, `RegisterWriteCausesReconfigure`, and `ReconfigureRegisterInfo`.

`m_reg_valid` tracks validity per LLDB register number. `m_gpacket_cached` records whether a whole-register `g` packet has populated the cache. `m_read_all_at_once` and `m_write_all_at_once` select packet strategy. Composite registers are represented through `RegisterInfo::value_regs`; invalidation dependencies use `RegisterInfo::invalidate_regs`.

## Control flow

Reads begin in `ReadRegister`, which calls `ReadRegisterBytes`. If the requested register is invalid and whole-register reads are enabled, `ReadRegisterBytes` tries `ReadAllRegisters` for the thread. Full-size replies validate every register; shorter non-empty replies mark only registers whose byte ranges fit. If the whole-register path is unavailable or insufficient, composite registers recursively read their primordial `value_regs`, while ordinary registers call `ReadRegister` on the gdb communication client. `ReadRegister` then materializes a `RegisterValue` either from combined constituent data or directly from `m_reg_data`.

Writes start in `WriteRegister`, which obtains a `DataExtractor` from the value. Composite writes split the data across parent registers and call `WriteRegisterBytes` for each parent. `WriteRegisterBytes` copies byte-ordered data into `m_reg_data`, acquires the gdb packet sequence lock, and either writes the whole register file or sends per-register writes through `SetPrimordialRegister`. Successful writes invalidate affected cached registers and optionally call `ReconfigureRegisterInfo` when the architecture plugin reports that the written register changes layout.

Checkpoint `ReadAllRegisterValues` first tries the remote `SaveRegisterState` packet and stores the returned save id; if unsupported it falls back to a local data buffer. Checkpoint restore uses `RestoreRegisterState` when a save id exists, otherwise writes the data buffer. Buffer-based `ReadAllRegisterValues` chooses the `g` packet unless the process asks to avoid it; otherwise it reads each non-slice register. Buffer-based `WriteAllRegisterValues` tries the `G` packet first and then falls back to individual register writes, with extra parsing logic for g-packet buffers that may or may not include slice registers.

## Dependencies

The file depends on `ProcessGDBRemote`, `ThreadGDBRemote`, `GDBRemoteCommunicationClient`, logging categories, `Architecture`, `ExecutionContext`, `Target`, `DataBufferHeap`, `DataExtractor`, `RegisterValue`, `StreamString`, and `StringExtractorGDBRemote`. It uses LLDB register metadata from `DynamicRegisterInfo` and `RegisterInfo`, plus LLVM enumeration helpers and target triples for architecture-specific workarounds.

## Integration points

This implementation is the register access layer for `ThreadGDBRemote` frames. It integrates with the remote packet client for `p`, `P`, `g`, `G`, save-register-state, restore-register-state, sync-thread-state, and packet locking. It also integrates with architecture plugins for dynamic register reconfiguration, such as ARM64 SVE/SME-related layout changes declared in the header. The process target architecture is consulted for an Apple iOS arm64 debugserver workaround that skips writing `fpsr` and `fpcr` in the per-register restore path.

## Risks

Register cache correctness is sensitive to byte offsets, byte order, and validity flags. Partial `g` packet replies are supported, but incorrect register metadata can cause false validity or missed data. Composite register handling depends on well-formed `value_regs` arrays ending in `LLDB_INVALID_REGNUM`. Whole-register restore has to account for nonconforming stubs that include slice registers in `g` data, so size heuristics must remain conservative. Packet-sequence lock failure prevents remote writes/reads and is only logged. Dynamic reconfiguration after writes can invalidate assumptions held by callers if they retain stale `RegisterInfo` pointers.

## Test/Build Signals

Build signals include successful override of the `RegisterContext` virtual interface and linkage with gdb-remote client packet methods. Test signals should cover per-register and whole-register read/write modes, composite register reads/writes, partial `g` packet replies, save/restore checkpoint fallback, `G` packet fallback to per-register writes, slice-register packet-size heuristics, packet lock failure logging, architecture-triggered reconfiguration, and the arm64 iOS `fpsr`/`fpcr` restore skip.
