# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFIRPeephole.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFIRPeephole.cpp`
Purpose: removes `llvm.stacksave`/`llvm.stackrestore` patterns to avoid unsupported dynamic-stack artifacts when possible.
Important symbols/configuration: `BPFIRPeepholeImpl()` detects single-use `stacksave` plus store and single-use load feeding `stackrestore`, erases them.
Dependencies: LLVM IR/intrinsic classes.
Integration role: late IR cleanup to keep BPF code free of unnecessary stack-pointer manipulations.
Risks: unconditional removal is only safe when eventual stack allocation is constant; comment notes SelectionDAG will still fail if dynamic allocation remains.
Study notes: very targeted peephole with verifier/codegen motivation rather than generic optimization.
