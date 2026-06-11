# Research: sources/llvm-project/llvm/lib/SandboxIR/User.cpp

Source group: `group-006378-b99d0466a99f`
Grouped report: `Docs/researches/groups/group-006378-b99d0466a99f_research.md`

## `sources/llvm-project/llvm/lib/SandboxIR/User.cpp`
- Purpose: implements SandboxIR user-side operand/use iteration and user mutation helpers.
- Important symbols: `OperandUseIterator`, `UserUseIterator`, `User::getOperandUseDefault`, `verifyUserOfLLVMUse`, `classof`, `setOperand`, `replaceUsesOfWith`.
- Dependencies: depends on `Use`, `Context`, and LLVM `User`/`Use` APIs.
- Integration role: this is the main abstraction for per-user operand traversal and targeted operand replacement inside SandboxIR.
- Risks: iteration can surface `nullptr` SandboxIR users if the corresponding LLVM users were not materialized; `replaceUsesOfWith()` does a manual callback/tracking scan before delegating to LLVM RUOW, so any mismatch between the scan and LLVM’s actual replacement behavior would desynchronize observers.
- Study notes: `classof` includes both explicit SandboxIR user classes and all instruction classes from the `.def` list, reflecting that every instruction is also treated as a `User`.
