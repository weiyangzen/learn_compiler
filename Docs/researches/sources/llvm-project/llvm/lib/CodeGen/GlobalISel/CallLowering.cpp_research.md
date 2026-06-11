# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CallLowering.cpp

Source group: `group-006278-38e377a92d34`
Grouped report: `Docs/researches/groups/group-006278-38e377a92d34_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CallLowering.cpp`
Purpose: shared GlobalISel call/return lowering support. This file translates IR call/return attributes and LLVM types into `CallLoweringInfo`, calling-convention assignments, and concrete GMIR copies/loads/stores for arguments, returns, `sret`, indirect passing, tail-call checks, and split/merged register forms.

Important symbols/configuration:
- `addFlagsFromAttrSet`, `getAttributesForArgIdx`, `getAttributesForReturn`, `setArgFlags`: map LLVM attributes onto `ISD::ArgFlagsTy`, including ABI-relevant flags like `sret`, `byval`, `byref`, `preallocated`, `swiftself`, extension hints, pointer addrspace, alignment, byval/byref sizes.
- `lowerCall(...)`: main front-end entry for lowering a `CallBase`; builds `CallLoweringInfo`, decides tail-call eligibility, handles ptrauth/kcfi/deactivation bundles, resolves direct vs indirect callee form, and inserts `sret` demotion when returns cannot be lowered directly.
- `splitToValueTypes`, `buildCopyFromRegs`, `buildCopyToRegs`, `mergeVectorRegsToResultRegs`: type/legalization bridge between ABI-assigned pieces and original LLTs, including scalar/vector splitting, bitcasts, trunc/ext, packed vector element handling, and pointer/int coercions.
- `determineAssignments`, `handleAssignments`, `determineAndHandleAssignments`: central calling-convention pipeline using `CCState`, `CCValAssign`, `ValueAssigner`, and `ValueHandler`.
- `insertSRet*` helpers: explicit stack object creation and load/store plumbing for structure-return demotion or incoming `sret` pointers.
- Tail-call support checks: `parametersInCSRMatch`, `resultsCompatible`, and early `CanBeTailCalled` gating in `lowerCall`.

Dependencies visible here:
- LLVM CodeGen/GlobalISel layers: `MachineIRBuilder`, `MachineRegisterInfo`, `MachineFrameInfo`, `CallingConvLower`, `TargetLowering`, `Utils`.
- IR-side metadata/attributes: `CallBase`, `Function`, operand bundles (`ptrauth`, `kcfi`, `deactivation_symbol`), `MD_callees`.
- ABI/type machinery: `DataLayout`, `EVT`/`MVT`/`LLT`, `CCState`, `CCValAssign`, `ISD::ArgFlagsTy`.

Integration role:
- This is the reusable target-independent substrate beneath target-specific `CallLowering` subclasses. Targets supply assignment logic and actual lowering hooks, while this file normalizes IR attributes/types, orchestrates CC assignment, and emits generic MIR for value shuffling and memory-based passing.
- It also connects several ABI-sensitive features that other GlobalISel stages depend on: pointer authentication metadata, convergence control tokens, `swiftasync/error/self`, byval copies, and `musttail`/tail-call eligibility.

Risks:
- Several explicit gaps/TODOs: missing attribute-to-flag mappings, incomplete vector coercion logic, FIXME on floating-point promotions, and endian-sensitive comments around memory offsets/bitconverts.
- Pointer information is repeatedly reconstructed after `CCValAssign` loses pointerness; this is subtle and easy to break for mixed int/pointer ABIs.
- Tail-call correctness depends on many conditions across attributes, stack usage, CSR matching, and result compatibility; regressions here are likely target- and ABI-specific.
- Indirect/byval/sret paths allocate stack objects and synthesize memory ops; alignment or size mistakes would be ABI-visible.
- Delayed outgoing register assignments are a non-obvious control-flow/split-point workaround for stack protector behavior.

Study notes:
- Read `lowerCall` first, then `determineAssignments`/`handleAssignments`; that gives the control skeleton.
- Track the distinction between `OrigRegs`/`Regs`, `OrigTy`/`ValTy`/`LocTy`, and incoming vs outgoing handlers; most complexity comes from those state transitions.
- `CCValAssign::LocInfo` and `ArgFlagsTy` drive nearly every branch; understanding those enums is key.
- The vector/scalar reconstruction helpers are effectively ABI legalization glue, not generic optimizations.
