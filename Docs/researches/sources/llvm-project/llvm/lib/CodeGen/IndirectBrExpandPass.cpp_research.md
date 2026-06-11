# Research: sources/llvm-project/llvm/lib/CodeGen/IndirectBrExpandPass.cpp

Source group: `group-006282-5df95cda3cf8`
Grouped report: `Docs/researches/groups/group-006282-5df95cda3cf8_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/IndirectBrExpandPass.cpp`
- Purpose: function pass that lowers IR `indirectbr` terminators into an integer-valued `switch`, replacing `blockaddr` constants with dense numeric labels.
- Main symbols: `runImpl`, `IndirectBrExpandPass::run`, and `IndirectBrExpandLegacyPass::runOnFunction`.
- Enablement/dependencies: only runs when `TargetSubtargetInfo::enableIndirectBrExpand()` is true; uses `TargetLowering`, `TargetMachine`, `DomTreeUpdater`, and optionally preserved/cached dominator-tree analyses.
- Rewrite strategy: collects `IndirectBrInst`s and all reachable successor blocks, rewrites each used `BlockAddress` to `inttoptr` of a unique non-zero index, then either replaces a single indirectbr in place or creates a shared `switch_bb` with a PHI combining multiple indirect branch addresses cast to a common pointer-sized integer type.
- CFG handling: degenerate indirect branches with zero successors become `unreachable`; if no usable `blockaddr` remains, all indirect branches are replaced with `unreachable`; otherwise edges are updated lazily through `DomTreeUpdater`.
- Case mapping: first successor block is default switch dest, remaining blocks become explicit `case` labels numbered densely from `1`.
- Integration role: target-specific fallback/canonicalization for backends that cannot or should not lower `indirectbr` natively, especially alongside switch lowering policies.
- Risks: comment explicitly notes incomplete handling of other `blockaddress` users such as asm-goto-like patterns; this pass assumes blockaddress uniqueness/use patterns and may pessimize code if switch lowering still creates jump tables later.
