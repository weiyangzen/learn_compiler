# Research: sources/llvm-project/llvm/lib/IR/BasicBlock.cpp

Source group: `group-006345-5b3b0ebe0370`
Grouped report: `Docs/researches/groups/group-006345-5b3b0ebe0370_research.md`

## `sources/llvm-project/llvm/lib/IR/BasicBlock.cpp`
- Purpose: implements `llvm::BasicBlock` behavior for IR block ownership, CFG queries, instruction ordering, block splitting/splicing, and the newer debug-info record model (`DbgMarker`/`DbgRecord`).
- Important symbols: `createMarker()`, `convertToNewDbgValues()`, `convertFromNewDbgValues()`, `getFirstNonPHI*()` family, `splitBasicBlock()`, `splitBasicBlockBefore()`, `replacePhiUsesWith()`, `replaceSuccessorsPhiUsesWith()`, `spliceDebugInfo*()`, `flushTerminatorDbgRecords()`, `renumberInstructions()`, trailing debug-record accessors via `LLVMContextImpl`.
- Dependencies: relies on IR node types from `Instructions.h`, CFG iterators from `CFG.h`, debug program support from `DebugProgramInstruction.h`, intrinsics/debug intrinsics, and `LLVMContextImpl` for per-block trailing debug records. Symbol table/list behavior is tied to `SymbolTableListTraits`.
- Integration role: this is core block mutation infrastructure used by most IR-building and optimization passes. It preserves PHI correctness, parent/symbol-table bookkeeping, and debug-info placement while blocks are inserted, removed, split, moved, or spliced.
- Risks: debug-record handling is subtle and stateful; iterator head/tail bits encode semantic intent for whether adjacent debug records move, so misuse can silently reorder debug info. Several routines assume canonical IR shapes (`return`-terminated musttail/deopt patterns, no trailing records after conversion back). Destructor behavior for taken block addresses rewrites `BlockAddress` users, so lifetime bugs here would be severe.
- Study notes: read this in three passes: block ownership/lifetime, CFG/PHI utilities, then debug-info migration/splice logic. The long `spliceDebugInfo*()` comments are effectively the design spec for the new debug-record transport semantics.
