# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Shared/SimpleRemoteEPCUtils.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/Shared/SimpleRemoteEPCUtils.cpp`
Purpose: transport implementation for simple remote EPC over file descriptors, including message framing and listener-thread lifecycle. Important pieces are `FDMsgHeader`, `FDSimpleRemoteEPCTransport::Create`, `start`, `sendMessage`, `readBytes`, `writeBytes`, `listenLoop`, and `disconnect`; bootstrap symbol names for dispatch context/function are also defined here. Dependencies include threads, endian helpers, raw `read`/`write`/`close`, and shared wrapper buffers; integration role is the low-level channel beneath `SimpleRemoteEPC` and its server. Risks/study notes: header encoding uses packed little-endian writes via casts, disconnect races are explicitly handled, and thread support is mandatory for this transport.
