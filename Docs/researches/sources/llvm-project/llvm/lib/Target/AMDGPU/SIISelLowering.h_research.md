# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.h

Source group: `group-006456-ae35b0ac8c39`
Grouped report: `Docs/researches/groups/group-006456-ae35b0ac8c39_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIISelLowering.h`
Defines `llvm::SITargetLowering`, the AMDGPU Southern Islands/GCN-specific `TargetLowering` implementation for SelectionDAG lowering. This header is the central declaration point for AMDGPU DAG legalization, custom lowering, calling convention handling, address-space behavior, post-isel fixups, known-bits/alignment reasoning, and atomic expansion hooks.

Important symbols and configuration:
- `SITargetLowering final : public AMDGPUTargetLowering` is the main target hook surface.
- Private lowering helpers cover kernel args and implicit args (`lowerKernArgParameterPtr`, `loadImplicitKernelArgument`, `getImplicitArgPtr`), memory/image/buffer intrinsics (`lowerImage`, `lowerSBuffer`, `splitBufferOffsets`, `setBufferOffsets`, `bufferRsrcPtrToVector`), FP ops (`LowerFDIV*`, `lowerFSQRT*`, `lowerFP_ROUND`, `lowerFLDEXP`, `lowerFCOPYSIGN`), vector ops (`lowerINSERT_VECTOR_ELT`, `lowerEXTRACT_VECTOR_ELT`, `lowerVECTOR_SHUFFLE`, `split*VectorOp`), traps/asm, and many DAG combine entry points (`perform*Combine`).
- Calling-convention and ABI-facing APIs include `getRegisterTypeForCallingConv`, `LowerFormalArguments`, `LowerReturn`, `LowerCall`, `LowerCallResult`, SGPR/VGPR allocation helpers, and pointer type overrides for unusual AMDGPU address spaces.
- Wait/ISA-sensitive behavior is exposed via hooks like `EmitInstrWithCustomInserter`, `PostISelFolding`, `AdjustInstrPostInstrSelection`, `finalizeLowering`, atomic IR expansion methods, and relocation decisions (`shouldEmitFixup`, `shouldEmitGOTReloc`, `shouldEmitPCReloc`, `shouldUseLDSConstAddress`).

Dependencies and integration role:
- Depends directly on AMDGPU target internals such as `GCNSubtarget`, `SIMachineFunctionInfo`, `SIRegisterInfo`, `SIDefines.h`, and base lowering in `AMDGPUISelLowering.h`.
- Integrates with both SelectionDAG and MachineInstr/GISel layers: it exposes DAG lowering/custom combine hooks and later-stage value-tracking hooks (`computeKnownBitsForTargetInstr`, `computeKnownAlignForTargetInstr`).
- This header is effectively the contract between generic LLVM codegen and AMDGPU-specific legalization/ABI machinery.

Risks:
- Very large surface area with many subtarget- and address-space-specific branches; correctness depends on consistent implementation across declaration/definition sites.
- Several comments describe intentional representational hacks, especially addrspace(8) pointer handling via `i128`/`v4i32`; these are ABI-fragile.
- Atomic expansion, tail-call eligibility, and special SGPR/VGPR allocation paths are all correctness-sensitive and likely to regress across ISA generations.

Study notes:
- Read this as an index of AMDGPU lowering responsibilities rather than an implementation file.
- The grouping of methods reveals subsystem boundaries: ABI/formal args, memory/image lowering, FP/vector legalization, DAG combines, machine post-processing, and atomic expansion.
- The comments around pointer types, buffer resource wrapping, and dynamic vector extract expansion are especially useful for understanding target-specific invariants.
