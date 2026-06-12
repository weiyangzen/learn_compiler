# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteRegisterContext.h

## Purpose

`GDBRemoteRegisterContext.h` declares the gdb-remote implementation of LLDB's `RegisterContext` interface. It exposes register metadata, register read/write operations, full-register save/restore, register-number conversion, and hooks for architecture-driven register-layout reconfiguration.

## Important APIs and Data Structures

`GDBRemoteDynamicRegisterInfo` extends `DynamicRegisterInfo` and declares `UpdateARM64SVERegistersInfos` and `UpdateARM64SMERegistersInfos`, which allow remote register definitions to be updated for scalable vector/matrix state.

`GDBRemoteRegisterContext` derives from `RegisterContext`. Its public overrides include `InvalidateAllRegisters`, `GetRegisterCount`, `GetRegisterInfoAtIndex`, `GetRegisterSetCount`, `GetRegisterSet`, `ReadRegister`, `WriteRegister`, both buffer and checkpoint forms of `ReadAllRegisterValues`/`WriteAllRegisterValues`, `ConvertRegisterKindToRegisterNumber`, `RegisterWriteCausesReconfigure`, and `ReconfigureRegisterInfo`.

Protected helpers include `ReadRegisterBytes`, `WriteRegisterBytes`, two overloads of `PrivateSetRegisterValue`, `SetAllRegisterValid`, `GetRegisterIsValid`, and `SetRegisterIsValid`. Private helpers `GetPrimordialRegister` and `SetPrimordialRegister` implement the remote access for actual underlying registers. The class stores shared dynamic register info, a vector of validity bits, a `DataExtractor` register byte cache, strategy flags for whole-register reads/writes, and the `m_gpacket_cached` flag.

## Control flow

Callers use the normal `RegisterContext` interface. Reads and writes are routed to the implementation, which maps LLDB register numbers through the dynamic register info and gdb-remote process-plugin register numbers. The validity helpers determine whether cached bytes can be reused or need to be fetched. Full-register operations operate either on a `DataBufferSP` or on a `RegisterCheckpoint`, allowing remote stubs that support explicit save/restore packets to avoid copying all register bytes locally.

## Dependencies

The header depends on `DynamicRegisterInfo`, `RegisterContext`, `ConstString`, `DataExtractor`, LLDB enumeration/private headers, and `GDBRemoteCommunicationClient`. It forward-declares `ThreadGDBRemote`, `ProcessGDBRemote`, and `GDBRemoteDynamicRegisterInfo`, and uses a shared pointer alias for register info ownership.

## Integration points

`ThreadGDBRemote` is a friend, allowing thread code to coordinate closely with this context. `ProcessGDBRemote` and `GDBRemoteCommunicationClient` provide the remote packet transport in the implementation. The class also plugs into architecture-specific register handling through `RegisterWriteCausesReconfigure` and `ReconfigureRegisterInfo`.

## Risks

The class relies on register numbers in `RegisterInfo::kinds[eRegisterKindLLDB]` being valid indexes into `m_reg_valid`. Assertions guard this, but release builds still return false for out-of-range validity checks. Because `DataExtractor` holds the cache, byte order and buffer sizing must be initialized correctly before private setters are used. Deleted copy/assignment avoids accidental duplication of cache state and thread association.

## Test/Build Signals

Build signals include conformance to `RegisterContext` virtual methods and visibility of the gdb-remote communication client declarations. Test signals should verify metadata counts/sets, register-number conversion, cache invalidation, checkpoint behavior, SVE/SME register-info update callers, and reconfiguration after architecture-sensitive writes.
