# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCIndirectionUtils.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/EPCIndirectionUtils.h`
- Purpose: executor-process version of ORC indirection utilities: indirect stubs, trampoline pool, and lazy call-through management backed by EPC memory/memory-manager services.
- Important symbols: `ABISupport` virtual interface for resolver/trampoline/stub emission, `Create` / `CreateWithABI`, `cleanup`, `writeResolverBlock`, `createIndirectStubsManager`, `getTrampolinePool`, `createLazyCallThroughManager`, and `setUpInProcessLCTMReentryViaEPCIU`.
- Dependencies / integration: composes `ExecutorProcessControl`, `jitlink::JITLinkMemoryManager`, `MemoryAccess`, and target-specific ABI writers supplied through `detail::ABISupportImpl<ORCABI>`. It is the remote analogue of the local utilities in `IndirectionUtils.h`.
- Risks / study notes: lifecycle is explicit: `cleanup` must run before destruction. Resolver block setup is stateful (`ResolverBlockAddr`, `ResolverBlock`, `TP`, `LCTM`), so misordered use is a likely source of bugs.
