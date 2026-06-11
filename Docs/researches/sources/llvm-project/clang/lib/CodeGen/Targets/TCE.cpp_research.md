# Research: sources/llvm-project/clang/lib/CodeGen/Targets/TCE.cpp

Source group: `group-004897-d8f90294772f`
Grouped report: `Docs/researches/groups/group-004897-d8f90294772f_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/TCE.cpp`
- Purpose: mostly default ABI lowering for TCE, with custom OpenCL kernel attribute handling.
- Important symbols: `TCETargetCodeGenInfo::setTargetAttributes()` recognizes `DeviceKernelAttr` and `ReqdWorkGroupSizeAttr`, adds `NoInline`, and emits `opencl.kernel_wg_size_info` named metadata.
- Dependencies: `DefaultABIInfo`, Clang OpenCL attrs, LLVM metadata APIs.
- Integration role: extends target codegen only at function-attribute emission time; ABI classification remains default.
- Risks: metadata emission assumes constant-evaluable work-group dimensions; unsupported future OpenCL attrs are not handled here. The boolean metadata operand is hardcoded `true` for “required”, with a comment noting `work_group_size_hint` is not yet implemented.
- Study notes: this file is small but important if investigating how frontend attrs become LLVM module metadata.
