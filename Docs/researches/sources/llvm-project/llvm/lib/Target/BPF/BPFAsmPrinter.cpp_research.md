# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFAsmPrinter.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFAsmPrinter.cpp`
Purpose: lowers BPF machine instructions to assembly/object output and emits BTF/jump-table/cleanup metadata.
Important symbols/configuration: `doInitialization()` creates `BTFDebug` when debug info exists; `doFinalization()` strips unused jump-table globals and weak trap symbol; `emitInstruction()` tracks `BPF_TRAP`, verifies predicates, and lowers via `BPFMCInstLower` or BTF path; `emitFunctionBodyEnd()` emits `.bpf_cleanup` tables; `emitJumpTableInfo()` emits globally visible `BPF.JT.*` objects.
Dependencies: `BTFDebug`, `BPFMCInstLower`, `BPFInstPrinter`, ELF MC APIs, `AsmPrinter`.
Integration role: final BPF backend emission stage for both instructions and target-specific metadata sections.
Risks: cleanup-section semantics reject type-specific catches/filters; finalization mutates module globals; BTF path can alter normal lowering behavior.
Study notes: this is the main late-stage emission file for BPF object output.
