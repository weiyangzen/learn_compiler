# Research: sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-protobuf.h

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-protobuf.h`
System-header protobuf stub for leak analysis. It defines opaque `Arena`, `MessageLite`, and especially `GetOwnedMessageInternal(Arena*, MessageLite*, Arena*)`, plus a control symbol `SomeOtherFunction(MessageLite*)`. Tests use the contrast between these two names to verify that only the recognized protobuf ownership helper causes escape/ownership transfer.
