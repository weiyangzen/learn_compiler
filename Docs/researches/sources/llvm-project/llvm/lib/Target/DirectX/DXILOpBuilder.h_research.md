# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILOpBuilder.h

Source group: `group-006499-a092816906e2`
Grouped report: `Docs/researches/groups/group-006499-a092816906e2_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILOpBuilder.h`
- Purpose: declares `llvm::dxil::DXILOpBuilder`, a helper for constructing DXIL op calls and DXIL ABI helper types/constants in IR.
- Important symbols: `createOp`/`tryCreateOp` build `dx.op.*` calls; `getResRetType`, `getCBufRetType`, `getHandleType`, `getResBind`, and `getResProps` expose DXIL-specific type/value construction; `getOpCodeName` maps enum to printable name.
- Dependencies: depends on `DXILConstants.h`, LLVM IR building APIs, `DXILABI.h`, `VersionTuple`, and shader-stage info from `Triple`.
- Integration role: central utility used by lowering passes to translate LLVM intrinsics/resource constructs into ABI-correct DXIL calls.
- Risks and study notes: correctness depends on hidden overload resolution in `getOpFunctionType`; version/stage fields imply op signatures may vary by DXIL version or shader profile, so downstream lowering assumes this builder enforces ABI legality.
