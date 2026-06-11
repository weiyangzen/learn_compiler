# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/Function.h

Source group: `group-006229-45868fe3e6c1`
Grouped report: `Docs/researches/groups/group-006229-45868fe3e6c1_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Function.h`
Wraps `llvm::Function` as a `GlobalWithNodeAPI` SandboxIR node and exposes argument/block traversal plus a few function-specific accessors. Important members are `getArg`, block iterators via `LLVMBBToBB`, `getFunctionType`, and alignment getters/setter; construction is again restricted to `Context::createFunction`. Dependencies are LLVM `Function`, SandboxIR globals/constants/basic blocks, and context interners. Integration role is the top-level SandboxIR entry for per-function graphs. Risks/study notes: parent/module access depends on context module mapping being populated, argument/block wrappers are assumed to already exist in the context tables, and the exposed API is intentionally narrower than full `llvm::Function`, with missing mutation surface likely delegated elsewhere.
