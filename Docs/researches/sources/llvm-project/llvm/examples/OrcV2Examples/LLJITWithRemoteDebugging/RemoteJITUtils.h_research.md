# Research: sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithRemoteDebugging/RemoteJITUtils.h

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithRemoteDebugging/RemoteJITUtils.h`
Header declaring the remote-executor utility surface: default executor discovery, local launch, TCP connect, and remote dylib loading. It is the narrow integration contract between the remote-debugging driver and the transport/process helpers, with Unix/non-Unix behavior intentionally hidden behind `Expected`-returning functions.
