# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/SimpleRemoteEPC.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/SimpleRemoteEPC.cpp`
Purpose: client-side executor process control over a remote transport, handling bootstrap/setup, wrapper RPCs, async result routing, and creation of remote-backed default services. Key methods are `setup`, `disconnect`, `callWrapperAsync`, `handleMessage`, `handleDisconnect`, `handleSetup`, `handleResult`, `handleCallWrapper`, plus service factories using bootstrap symbol lookup. Dependencies include `SimpleRemoteEPCTransport`, ORC shared bridge names, generic EPC memory/dylib/memory-access implementations, and async sequencing/state maps. Risks/study notes: setup uses reserved sequence `0`, disconnect must fail all pending wrapper calls, and message opcode validation plus sequence-number bookkeeping are core to avoiding hangs or mismatched responses.
