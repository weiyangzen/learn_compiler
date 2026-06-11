# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/SimpleRemoteEPC.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/SimpleRemoteEPC.h`
Purpose: declares the client-side `ExecutorProcessControl` implementation that talks to a remote executor using the simple transport protocol. Important symbols/config: templated `Create`, remote run helpers, `callWrapperAsync`, `handleMessage`, `handleDisconnect`, per-call sequence numbers, and `PendingCallWrapperResults`. Dependencies/integration: layers `ExecutorProcessControl` over `SimpleRemoteEPCTransport`, bootstrap setup, and wrapper-function round trips. Risks/study notes: correctness depends on setup completing before use, matching `SeqNo` bookkeeping, and proper disconnect signaling through `DisconnectCV`.
