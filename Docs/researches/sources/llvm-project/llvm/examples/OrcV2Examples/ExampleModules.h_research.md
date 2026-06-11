# Research: sources/llvm-project/llvm/examples/OrcV2Examples/ExampleModules.h

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/ExampleModules.h`
Shared helper header containing embedded IR text (`Add1Example`) plus inline helpers to parse IR strings/files into `orc::ThreadSafeModule` and to convert `SMDiagnostic` into `Error`. It is a common dependency for most ORCv2 examples, and its main study point is the “module + owned `LLVMContext`” packaging pattern required by ORCv2 concurrency APIs.
