# Research: sources/llvm-project/llvm/include/llvm/IR/AbstractCallSite.h

Source group: `group-006197-d14106ea24d3`
Grouped report: `Docs/researches/groups/group-006197-d14106ea24d3_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/AbstractCallSite.h`
- Purpose: uniform wrapper over direct calls, indirect calls, and callback-style “hidden” calls mediated through broker functions.
- Important symbols: `AbstractCallSite`, nested `CallbackInfo::ParameterEncodingTy`, constructor from `Use*`, `getCallbackUses`, `isDirectCall`, `isIndirectCall`, `isCallbackCall`, `getCallArgOperandNo`, `getCallArgOperand`, `getCalledOperand`, `getCalledFunction`, plus helpers `forEachCallbackCallSite` and `forEachCallbackFunction`.
- Dependencies: LLVM IR call/instruction/value classes, `ConstantExpr`, `SmallVector`, assertions.
- Integration role: lets analyses reason about callback invocation semantics using the same interface they use for ordinary call sites. The key abstraction is mapping callee parameters back to original call operands.
- Risks: callback mappings are partial by design, so `getCallArgOperand*` may yield `-1`/`nullptr`; correctness depends on metadata-derived `ParameterEncoding`; constant-cast callee uses require special handling and can be subtle.
- Study notes: the first encoding entry is always the callback callee operand, remaining entries map callback parameter positions to broker-call arguments. The constructor-from-`Use` design is important: different uses of the same instruction may define different abstract call sites.
