# Research: sources/llvm-project/clang/lib/CodeGen/EHScopeStack.h

Source group: `group-004890-2e51079731e8`
Grouped report: `Docs/researches/groups/group-004890-2e51079731e8_research.md`

## `sources/llvm-project/clang/lib/CodeGen/EHScopeStack.h`
- Purpose: declares the exception/cleanup scope stack abstraction used by CodeGen to model normal cleanups, EH cleanups, filters, catches, terminate scopes, and unresolved branch fixups.
- Important symbols:
  - `BranchFixup` records forward branches to labels not yet emitted, including optimistic branch block, final destination, destination index, and original `UncondBrInst`.
  - `InvariantValue`, `DominatingValue`, and `DominatingPointer` are metaprogramming hooks for saving/restoring values so cleanup-emission code can safely reference dominating operands later.
  - `CleanupKind` is a bitmask describing normal/EH/lifetime/fake-use/SEH-finally cleanup behavior.
  - `EHScopeStack::Cleanup` is the POD-like polymorphic base for cleanup payloads; `Emit(CodeGenFunction&, Flags)` is the core callback.
  - `ConditionalCleanup<T,...>` stores saved dominating values and reconstructs a cleanup object on emission.
  - `stable_iterator` is the durable depth token used because pushes invalidate raw iterators.
- Dependencies/configuration:
  - Uses raw buffer management (`StartOfBuffer`, `EndOfBuffer`, `StartOfData`) instead of standard containers because cleanup entries are variable-sized and stack-like.
  - Depends on LLVM IR types (`BasicBlock`, `Instruction`, `Value`) and `CodeGenFunction`.
- Integration role:
  - Core codegen control-flow substrate for cleanup threading: when scopes are popped, pending gotos/branches can be rerouted through emitted cleanup blocks.
  - Provides the public interface used elsewhere in CodeGen, while implementation details live in `CGCleanup.cpp`/`CGException.cpp`.
- Risks:
  - Cleanup objects must be “POD-like”; destructors are not run and objects may be freely copied/moved in raw storage.
  - Manual memory/layout management plus `memcpy`-based `pushCopyOfCleanup` means cleanup payloads must obey strict representation assumptions.
  - API correctness depends on stable/unstable iterator discipline; pushes invalidate normal iterators.
  - `BranchFixups` are only valid in scopes with normal cleanups; misuse is assertion-guarded, not type-guarded.
- Study notes:
  - The conceptual model is: raw stack of scope records + durable depth tokens + deferred cleanup emission.
  - `Flags` on `Cleanup` are the key to understanding why one cleanup class can serve both normal and EH emission contexts.
