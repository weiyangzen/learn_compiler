# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CallViaEPC.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CallViaEPC.h`
Defines the generic mechanism for calling executor wrapper functions through `ExecutorProcessControl`: `callViaEPC` async/sync helpers plus `EPCCaller` and `EPCCall`. Important internals are `detail::CallViaEPCRetValueTraits` and `CallViaEPCHandlerTraits`, which infer handler result types from `Expected<T>`/`Error`-style callbacks; dependencies are callable traits, EPC, `Error`, and MSVC workaround types. Integration role is transport plumbing between ORC host code and executor-side wrapper functions, with risks around template overload selection, blocking sync calls using promises/futures, and the requirement that serializers produce/consume `WrapperFunctionBuffer` exactly.
