# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFISelLowering.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFISelLowering.cpp`
Defines `BPFTargetLowering`, which sets legalization policy, calling convention lowering, custom lowering hooks, and custom inserter expansion behavior for BPF. The constructor is the configuration center: it registers `GPR`/`GPR32`, toggles many `ISD` actions based on subtarget features (`HasAlu32`, `HasJmp32`, `HasMovsx`, `hasGotox`, `hasLoadAcqStoreRel`, etc.), controls inline memop expansion with `BPFExpandMemcpyInOrder`, and configures alignment/atomic/jumptable behavior. Integration-critical methods are `LowerFormalArguments`, `LowerCall`, `LowerReturn`, `LowerCallResult`, `LowerBR_CC`, `LowerSELECT_CC`, `LowerGlobalAddress`, `LowerTRAP`, and `EmitInstrWithCustomInserter`, which materializes select diamonds, `LDIMM64`, and memcpy scratch-register plumbing. Main risks are feature-dependent semantic differences, explicit user-facing diagnostics for unsupported atomics/division/stackalloc, and several places where BPF verifier constraints shape lowering decisions more than generic LLVM legality.
