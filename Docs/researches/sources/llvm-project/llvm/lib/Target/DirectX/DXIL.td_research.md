# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXIL.td

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXIL.td`
- Purpose: master TableGen schema for DXIL opcodes, op classes, shader stages, overload types, versioned attributes, and intrinsic-lowering metadata.
- Important symbols: `Version`, `DXILOpParamType`, `DXILOpClass`, `DXILShaderStage`, `DXILAttribute`, `IntrinSelect`, `DXILOp`, and concrete op records like `Abs`, `CreateHandle`, `CBufferLoadLegacy`, `WaveActiveOp`.
- Configuration content: encodes opcode numbers, docs, argument/result types, overload sets by DXIL version, legal stages by version, and function attributes.
- Integration role: drives generation of `DXILOperation.inc`, which feeds opcode enums, builders, attribute lookup, overload validation, and lowering tables in C++.
- Dependencies: includes `llvm/IR/Intrinsics.td` and maps many DXIL ops from LLVM intrinsics.
- Risks/study notes: this file is protocol-defining; mistakes change generated enums/signatures/validation globally. The visible subset includes sentinel/removed-stage handling and many version-gated overload/stage rules.
