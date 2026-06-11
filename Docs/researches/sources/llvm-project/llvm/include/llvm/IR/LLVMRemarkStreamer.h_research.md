# Research: sources/llvm-project/llvm/include/llvm/IR/LLVMRemarkStreamer.h

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/LLVMRemarkStreamer.h`
- Purpose: Declares the adapter that converts LLVM optimization diagnostics into serializable remark records and manages remark output lifetimes.
- Important symbols/configuration:
  - `LLVMRemarkStreamer` wraps `remarks::RemarkStreamer` and exposes `emit(const DiagnosticInfoOptimizationBase &)`.
  - `toRemark(...)` is the key conversion boundary from IR diagnostic objects to `remarks::Remark`.
  - `LLVMRemarkSetupErrorInfo<...>` plus the three concrete error types normalize setup failures for file, pass-pattern, and format problems.
  - `LLVMRemarkFileHandle` is RAII around `ToolOutputFile`; its nested `Finalizer` guarantees finalization/deregistration before file teardown.
  - Setup APIs exist for file-backed and raw-stream-backed emission, both with pass filters, format, hotness, and optional threshold.
- Dependencies: `llvm/Remarks/Remark.h`, `Error`/`Expected`, `ToolOutputFile`, `LLVMContext`, optimization diagnostic base class.
- Integration role: Connects pass diagnostics and `LLVMContext` remark streamers to emitted `.yaml`/bitstream-style remark outputs without exposing callers to lifecycle hazards.
- Risks:
  - Correct destruction order matters; closing the output before `finalizeLLVMOptimizationRemarks()` is explicitly unsafe.
  - `toRemark` result lifetime is tied to diagnostic object lifetime, so consumers must emit immediately.
- Study notes: Follow from `LLVMContext::{set,get}LLVMRemarkStreamer` and implementation of setup/finalize helpers to understand registration and file format selection.
