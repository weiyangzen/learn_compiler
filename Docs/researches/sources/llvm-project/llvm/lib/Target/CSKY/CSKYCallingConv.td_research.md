# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYCallingConv.td

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYCallingConv.td`
Purpose: declarative CSKY callee-saved sets and ABIv2 soft/hard-float calling conventions. Important configuration: `CSR_*` register masks plus `CC_CSKY_ABIV2_SOFT`, `RetCC_CSKY_ABIV2_SOFT`, `CC_CSKY_ABIV2_FP`, and `RetCC_CSKY_ABIV2_FP`, including custom hooks for soft `f64`. Integration role: feeds generated calling-convention logic used by CSKY lowering and frame/register preservation. Risks/study: ABI behavior is split between this file and `CSKYCallingConv.h`, so both must be read together for 64-bit and FP cases.
