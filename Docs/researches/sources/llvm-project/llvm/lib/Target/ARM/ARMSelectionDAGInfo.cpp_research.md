# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMSelectionDAGInfo.cpp

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSelectionDAGInfo.cpp`
- Implements ARM-specific SelectionDAG lowering hooks: names ARM custom SDNodes, classifies ARM memory opcodes, selectively suppresses generic verifier complaints for known ARM node shape mismatches, and lowers memcpy/memmove/memset.
- The main logic is `EmitSpecializedLibcall` and `shouldGenerateInlineTPLoop`: libcalls are remapped to aligned AEABI variants or `memclr`, memset argument order is rewritten to RTABI form, and MVE-capable targets can emit `ARMISD::MEMCPYLOOP` / `MEMSETLOOP` tail-predicated loops under a hidden CLI flag and subtarget thresholds.
- Integration depends on `ARMSubtarget`, `ARMTargetLowering`, `SelectionDAG`, `RTLIB`, and generated `ARMGenSDNodeInfo`; risks are verifier exceptions masking real regressions, inline memcpy only handling aligned 4-byte chunks plus byte tails, and TP-loop generation being policy-heavy and optimization-level dependent.
