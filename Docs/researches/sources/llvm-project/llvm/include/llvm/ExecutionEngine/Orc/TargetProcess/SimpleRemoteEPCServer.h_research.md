# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/SimpleRemoteEPCServer.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/SimpleRemoteEPCServer.h`
Purpose: executor-side server for the simple remote EPC protocol, including setup, dispatch, and bootstrap-service hosting. Important symbols/config: `Dispatcher`, `ThreadDispatcher`, nested `Setup`, templated `Create`, `handleMessage`, `waitForDisconnect`, `sendSetupMessage`, and `PendingJITDispatchResults`. Dependencies/integration: aggregates transport, bootstrap services, wrapper-function dispatch, and default dylib-management service. Risks/study notes: lifecycle state (`ServerRunning`/`ShuttingDown`/`ShutDown`) and cross-thread result delivery are central; startup adds bootstrap symbols before sending setup, so symbol publication order is part of the protocol.
