# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/SimpleRemoteEPCUtils.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/SimpleRemoteEPCUtils.h`
Purpose: defines the simple remote EPC transport protocol, bootstrap payloads, FD transport, and remote symbol-lookup structs. Important symbols/config: `SimpleRemoteEPCOpcode`, `SimpleRemoteEPCExecutorInfo`, transport client/transport interfaces, `FDSimpleRemoteEPCTransport`, `RemoteSymbolLookup(Set)`, and SPS signature typedefs. Dependencies/integration: this is the host/executor message layer underneath `SimpleRemoteEPC` and `SimpleRemoteEPCServer`. Risks/study notes: several `SPSSerializationTraits` methods in this header return `size_t` for `serialize`/`deserialize` where the trait convention elsewhere is `bool`; it may compile via implicit conversion but is an API-quality smell worth verifying.
