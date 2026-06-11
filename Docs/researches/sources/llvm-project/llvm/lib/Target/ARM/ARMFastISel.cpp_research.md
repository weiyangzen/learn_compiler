# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMFastISel.cpp

Source group: `group-006475-21a4eff0399c`
Grouped report: `Docs/researches/groups/group-006475-21a4eff0399c_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMFastISel.cpp`
Purpose: ARM backend implementation of LLVM `FastISel`, providing a fast but incomplete instruction-selection path from LLVM IR to `MachineInstr` for common scalar ARM/Thumb cases. It is heavily feature-gated and falls back to SelectionDAG whenever legality, ABI, or complexity exceeds what this file handles.

Important symbols/configuration:
- `Address`: small helper abstraction for memory operands with either register base or frame-index base plus signed offset.
- `ARMFastISel`: owns subtarget/context handles (`Subtarget`, `TII`, `TLI`, `TM`, `AFI`, `isThumb2`) and overrides the main FastISel hooks: `fastSelectInstruction`, `fastMaterializeConstant`, `fastMaterializeAlloca`, `tryToFoldLoadIntoMI`, `fastLowerArguments`.
- `#include "ARMGenFastISel.inc"`: tablegen-generated target-specific helpers are part of the selector surface.
- Core emission helpers: `fastEmitInst_*`, `ARMEmitLoad`, `ARMEmitStore`, `ARMEmitCmp`, `ARMEmitIntExt`, `ARMMaterialize*`, `ARMLowerPICELF`, `AddOptionalDefs`.
- Call/ABI path: `CCAssignFnForCall`, `ProcessCallArgs`, `FinishCall`, `SelectCall`, `ARMEmitLibcall`.
- Control-flow and conversion selectors: `SelectBranch`, `SelectCmp`, `SelectSelect`, `Select{FPExt,FPTrunc,IToFP,FPToI,Trunc,IntExt,Shift}`.

Dependencies:
- ARM backend internals: `ARMSubtarget`, `ARMBaseInstrInfo`, `ARMCallingConv`, `ARMConstantPoolValue`, `ARMMachineFunctionInfo`, `ARMAddressingModes`, `ARMBaseInfo`.
- Generic codegen infrastructure: `FastISel`, `MachineInstrBuilder`, `CCState`, `MachineConstantPool`, `TargetLowering`, `FunctionLoweringInfo`.
- IR-side legality and constants handling via `Type`, `Constant`, `IntrinsicInst`, `DataLayout`.
- ABI/calling convention tables such as `RetCC_ARM_AAPCS_VFP`, `CC_ARM_APCS`, etc.

Integration role:
- Sits on the fast path used only when `ARMSubtarget::useFastISel()` is enabled in `ARM::createFastISel`.
- Emits ARM/Thumb/Thumb2 machine instructions directly, including predicates/CPSR plumbing through `AddOptionalDefs`.
- Handles limited PIC/global materialization, constant-pool loads, small `memcpy` inline expansion, and simple argument lowering for up to four integer args in registers.
- Optimizes a small load+extend pattern in `tryToFoldLoadIntoMI` by replacing extend instructions with directly sign/zero-extending loads.

Risks:
- Coverage is intentionally narrow: many paths bail out for vectors, aggregates, atomics, varargs, unusual attributes, multi-register returns, unsupported address spaces, soft-float gaps, TLS/PIC corner cases, and Thumb1 limitations.
- Feature sensitivity is high: code paths differ on `isThumb2`, VFP availability, `useMovt`, PIC mode, hard/soft float ABI, execute mode, and ELF/Mach-O behavior.
- Several explicit `FIXME`/`TODO` notes mark unsupported or fragile areas: 64-bit moves, unaligned f64 memory ops, custom vector arg lowering, load/store addressing simplifications, memmove conservatism, and fast TLS support.
- Predicate/CPSR handling is subtle; `AddOptionalDefs`, optional-def detection, and NEON predicate insertion depend on exact instruction metadata and may be easy to regress.

Study notes:
- This file is best read as clusters: constant/address materialization, load/store selection, compare/branch lowering, call ABI lowering, then miscellaneous conversions.
- The main design pattern is “try a narrow legal fast path; otherwise return `false` and let SelectionDAG do the real work.”
- `ARMSimplifyAddress` and `AddLoadStoreOperands` are central for understanding how IR pointer expressions become ARM addressing forms.
- `ProcessCallArgs`/`FinishCall` show how FastISel reuses normal ARM calling-convention assignment machinery rather than reimplementing ABI layout.
