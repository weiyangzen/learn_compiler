# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CallSPSViaEPC.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CallSPSViaEPC.h`
Builds SPS-based calling utilities on top of `CallViaEPC.h`: `detail::SPSCallSerializationImpl`, `SPSCallSerializer`, `SPSEPCCaller`, and `SPSEPCCall`. Dependencies are `CallViaEPC.h`, callable-traits helpers, and `Shared/SimplePackedSerialization.h`; integration role is typed serialization/deserialization for executor wrapper-function calls with either non-void or void signatures. Risks are mostly template-contract related: the SPS signature must match the executor function exactly, serialization failure returns `StringError`, and the “return buffer empty for void” convention is strict.
