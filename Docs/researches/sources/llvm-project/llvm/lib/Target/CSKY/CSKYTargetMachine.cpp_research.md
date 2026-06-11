# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYTargetMachine.cpp

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYTargetMachine.cpp`
- Purpose: registers the CSKY target machine, builds per-function subtargets, creates machine-function info, and installs target-specific passes.
- Important symbols/configuration: `LLVMInitializeCSKYTarget`, `getSubtargetImpl(const Function&)`, `createMachineFunctionInfo`, and inner `CSKYPassConfig` with `addIRPasses`, `addInstSelector`, `addPreEmitPass`.
- Dependencies: depends on target registration, constant-island and DAG isel passes, `CSKYMachineFunctionInfo`, `CSKYTargetObjectFile`, and `CSKYSubtarget`.
- Integration role: top-level backend entry point for LLVM’s codegen pipeline. It controls subtarget caching keying by `target-cpu`, `tune-cpu`, and `target-features`, and wires in atomic expansion plus the CSKY constant-island pass.
- Risks: subtarget cache key is raw string concatenation of CPU, tune CPU, and feature string; practically fine, but brittle if separators ever matter. Hard-float without FP extension only emits a warning to `errs()` rather than hard failing, so misconfiguration degrades silently.
- Study notes: the pass pipeline is short and instructive: generic atomic expansion, CSKY DAG isel, then a pre-emit constant-islands pass.
