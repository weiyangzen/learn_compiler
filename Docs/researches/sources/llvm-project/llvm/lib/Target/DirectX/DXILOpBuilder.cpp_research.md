# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILOpBuilder.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILOpBuilder.cpp`
- Purpose: constructs validated `dx.op.*` function declarations/calls and DXIL helper struct constants/types.
- Important symbols: `DXILOpBuilder`, internal `OverloadKind`, `OpCodeProperty`, `getDXILOpFunctionType`, `getTypeFromOpParamType`, `getDXILAttributes`, `getDXILFnAttributeList`, `tryCreateOp`, `createOp`, `getResRetType`, `getCBufRetType`, `getHandleType`, `getResBind`, `getResProps`.
- Dependencies: generated `DXILOperation.inc`, `DXILConstants.h`, target triple DXIL version/environment, LLVM type system, and attribute builders.
- Validation logic: checks overload legality against versioned masks, validates shader-stage availability, rejects removed ops, constructs canonical `dx.op.<opclass>[.<type>]` names, and injects opcode as argument 0.
- ABI/type role: materializes named struct types like `dx.types.Handle`, `dx.types.ResRet.*`, `dx.types.CBufRet.*`, `dx.types.ResBind`, `dx.types.ResourceProperties`, `dx.types.splitdouble`, `dx.types.i32c`, and `dx.types.Dimensions`.
- Risks/study notes: overload-kind handling for structs is explicitly called a hack; invalid builder use either returns `Error` from `tryCreateOp` or hits `llvm_unreachable` via `createOp`; this file is tightly coupled to `DXIL.td`/`DXILOperation.inc` schema.
