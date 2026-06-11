# Research: sources/llvm-project/llvm/lib/Target/ARM/MVEGatherScatterLowering.cpp

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MVEGatherScatterLowering.cpp`
- Purpose: IR-level ARM MVE pass that lowers generic `llvm.masked.gather` / `llvm.masked.scatter` intrinsics into ARM MVE-specific gather/scatter intrinsics, while also rewriting address expressions into forms that MVE supports efficiently.
- Core pass: `MVEGatherScatterLowering : FunctionPass`, gated by `EnableMaskedGatherScatters` and `ARMSubtarget::hasMVEIntegerOps()`.
- Major responsibilities: legality checks (`isLegalTypeAndAlignment`), pointer decomposition (`lookThroughBitcast`, `decomposePtr`, `decomposeGEP`, `computeScale`), constant/increment analysis (`getIfConst`, `getVarAndConst`), direct lowering (`lowerGather`, `lowerScatter`), and address-loop optimizations (`optimiseAddress`, `optimiseOffsets`, `pushOutAdd`, `pushOutMulShl`, `foldGEP`).
- Important lowering variants: base-pointer gathers/scatters, base+offset forms, predicated/unpredicated forms, extending/truncating integration, incrementing “writeback” forms, and special QI-style incrementing patterns for loop IVs.
- Dependencies: LoopInfo, TargetPassConfig/TargetMachine/ARMSubtarget, DataLayout, IRBuilder, ARM MVE intrinsics, pattern matching, local simplification utilities.
- Integration role: canonicalization bridge between target-independent masked memory IR and target-specific MVE intrinsics expected by later ARM lowering/isel.
- Risks: many transformations rely on narrow structural patterns: simple GEPs, fixed vector sizes, loop-header PHIs, constant increments, and offset-width safety. Failed pattern matches conservatively bail out, but incorrect offset overflow reasoning would miscompile. The pass mutates loop IV/address structure, so use-def and dominance assumptions matter.
- Study notes: the main mental split is “can this become base+vector-offset?” vs “can this become vector-of-pointers or incrementing writeback?”. `decomposeGEP` and `tryCreateIncrementingWBGatScat` are the most ARM-specific pieces.
