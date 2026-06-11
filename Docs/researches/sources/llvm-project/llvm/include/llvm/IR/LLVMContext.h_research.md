# Research: sources/llvm-project/llvm/include/llvm/IR/LLVMContext.h

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/LLVMContext.h`
- Purpose: Declares `LLVMContext`, LLVM IR’s per-context global state owner: type/constant uniquing, metadata IDs, diagnostic plumbing, remark streamers, sync scopes, GC naming, and various compilation-wide knobs.
- Important symbols/configuration:
  - `LLVMContextImpl *const pImpl` hides implementation/state.
  - Fixed metadata kind enum is populated from `FixedMetadataKinds.def`; operand bundle IDs are hard-coded (`OB_deopt`, `OB_funclet`, etc.) and must match constructor setup.
  - Sync scope IDs reserve stable values for `SingleThread = 0` and `System = 1`.
  - Diagnostics API spans raw callbacks, owning `DiagnosticHandler`, hotness/misexpect controls, and `diagnose`/`emitError`.
  - Remark infrastructure is split into generic `remarks::RemarkStreamer` and IR/MIR-focused `LLVMRemarkStreamer`.
  - Yield callback API explicitly allows LLVM to hand control back to clients during long-running compilation.
  - Stores compile-time defaults like target CPU/features and debug atom group numbering.
- Dependencies: C API types (`llvm-c/Types.h`), diagnostics, remark classes, `Function`, `Module`, `Instruction`, `OptPassGate`, `StringRef`, `Twine`.
- Integration role: Core rendezvous point for almost every IR object; `Module` and metadata registration APIs delegate through it. Also anchors C bindings and pass/diagnostic policy.
- Risks:
  - Header explicitly states no locking guarantees; one-context-per-thread is the intended model.
  - Several enums/IDs are ABI-sensitive and must stay synchronized with implementation.
  - Yield callback semantics are restrictive: most context APIs are invalid during yield.
- Study notes: Read this alongside `LLVMContextImpl` and `LLVMContext.cpp` to see actual storage for metadata IDs, bundle tags, remarks, and diagnostics.
