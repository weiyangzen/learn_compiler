# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/SimpleRemoteEPCServer.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/SimpleRemoteEPCServer.cpp`
Purpose: server-side counterpart to `SimpleRemoteEPC`, responsible for setup packets, wrapper-call dispatch, result routing, service shutdown, and transport lifecycle. Important pieces are `ThreadDispatcher`, `defaultBootstrapSymbols`, `sendSetupMessage`, `handleMessage`, `handleCallWrapper`, `doJITDispatch`, `jitDispatchEntry`, `handleDisconnect`, and `waitForDisconnect`. Dependencies include remote transport, bootstrap symbol maps, target bootstrap helpers, default host bootstrap values, and async seqno/promise bookkeeping. Risks/study notes: shutdown ordering is careful: fail pending requests, stop dispatcher, then stop services; setup opcode is only sent server-to-client, and mis-sequenced results are treated as hard errors.
