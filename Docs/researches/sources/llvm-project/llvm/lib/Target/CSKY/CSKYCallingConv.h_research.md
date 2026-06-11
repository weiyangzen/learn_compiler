# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYCallingConv.h

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYCallingConv.h`
Purpose: handwritten calling-convention helpers for 64-bit values under the CSKY ABIv2 soft-float ABI. Important symbols: `CC_CSKY_ABIV2_SOFT_64` and `Ret_CSKY_ABIV2_SOFT_64`, which allocate paired GPRs or spill to stack with 8-byte slots aligned to 4. Integration role: complements the declarative `.td` calling-convention rules for cases TableGen alone does not express. Risks/study: partial register-pair allocation logic and stack padding behavior are manual, so mismatches with return/argument lowering are worth checking.
