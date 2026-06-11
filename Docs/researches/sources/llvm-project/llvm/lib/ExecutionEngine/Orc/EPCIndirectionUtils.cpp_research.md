# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/EPCIndirectionUtils.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/EPCIndirectionUtils.cpp`
Provides executor-process-backed trampolines, indirect stubs, and lazy call-through infrastructure using a `jitlink::JITLinkMemoryManager` plus `MemoryAccess`. `EPCTrampolinePool` allocates RX pages and emits ABI-specific trampolines, `EPCIndirectStubsManager` allocates stub/pointer pairs via `EPCIndirectionUtils::getIndirectStubs` and updates pointer cells via 32/64-bit writes, and `EPCIndirectionUtils::Create` selects ABI support by target arch/OS before exposing resolver-block, trampoline-pool, and lazy-call-through helpers. Integration role is remote-capable indirection for lazy/JIT dispatch; study pointer-size branching, resolver-block emission, and cleanup ordering, since correctness depends on ABI-specific code generators and remote memory writes being perfectly aligned with target conventions.
