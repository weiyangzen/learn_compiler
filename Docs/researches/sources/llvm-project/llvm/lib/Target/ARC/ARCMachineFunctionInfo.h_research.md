# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCMachineFunctionInfo.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCMachineFunctionInfo.h`
Defines ARC-specific `MachineFunctionInfo`. It stores varargs frame state, caller/callee stack-return coordination, and `MaxCallStackReq`.

Important fields:
- `VarArgsFrameIndex`: fixed object holding spilled vararg registers.
- `ReturnStackOffset` with one-shot setter guard.
- `MaxCallStackReq`: max dynamic outgoing-call area accumulated from call-frame pseudos.

Integration:
- Used by lowering (`LowerCallArguments`, `LowerReturn`, `LowerVASTART`) and frame lowering (`emitPrologue`, `emitEpilogue`, call-frame elimination).
- Constructed by `ARCTargetMachine`.

Risks / study notes:
- `VarArgsFrameIndex` default is `0`, which is also a valid frame index in LLVM; correctness depends on only reading it after explicit setup.
- `ReturnStackOffset` is assertion-guarded against unset or double-set use.
