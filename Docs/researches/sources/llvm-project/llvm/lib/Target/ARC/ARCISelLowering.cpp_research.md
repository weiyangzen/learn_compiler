# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCISelLowering.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCISelLowering.cpp`
Defines `ARCTargetLowering`: legal/expand/custom action tables plus custom lowering for calls, returns, varargs, branches, compares, globals, jump tables, and frame address access.

Important behavior:
- Only `i32` GPR class is registered; `i64` `READCYCLECOUNTER` is synthesized from legal `i32`.
- Custom DAG nodes are used for compare/conditional move (`ARCISD::CMP`, `CMOV`), conditional branches (`BRcc`), calls (`BL`, `JL`), returns, jump-table/global wrappers.
- Varargs handling saves unused argument registers `R0..R7` into a fixed object and records that frame index in `ARCFunctionInfo`.
- Call lowering computes outgoing arg locations with `CC_ARC`, emits `CALLSEQ_START/END`, uses direct target globals/externals when possible, and adds the call-preserved mask.
- Return lowering supports memory returns for non-vararg functions by creating fixed stack objects at return offsets.

Dependencies:
- Consumes `ARCGenCallingConv.inc`, `ARCFunctionInfo`, `ARCInfo.h` condition codes, and ARC-specific SD nodes defined in tablegen.
- Works with frame lowering via saved `ReturnStackOffset` and varargs frame index.

Risks / study notes:
- Tail calls are fully disabled.
- Addressing / type support is intentionally narrow; most non-`i32` ops expand.
- Memory-return logic depends on matching caller/callee stack-offset accounting.
