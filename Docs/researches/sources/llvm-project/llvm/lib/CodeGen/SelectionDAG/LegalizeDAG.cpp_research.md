# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeDAG.cpp

Source group: `group-006305-b75b3e418ef7`
Grouped report: `Docs/researches/groups/group-006305-b75b3e418ef7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeDAG.cpp`

`SelectionDAG::Legalize()` is the post-type-legalization pass that rewrites illegal or unsupported DAG nodes into legal target forms. In this excerpt, the main driver is `SelectionDAGLegalize`, which classifies each node via `TargetLowering` (`Legal` / `Custom` / `Expand` / `LibCall` / `Promote`) and then either keeps it, lowers it, expands it into other DAG ops, promotes it to a wider legal type, or replaces it with a runtime call. The file also owns node replacement bookkeeping (`LegalizedNodes`, `UpdatedNodes`) and the top-level fixed-point iteration over the DAG.

Important symbols and mechanics:
- `SelectionDAGLegalize`: central state carrier with `TM`, `TLI`, `DAG`, and replacement helpers like `ReplaceNode`, `ReplaceNodeWithValue`, `ReplacedNode`.
- `LegalizeOp`: dispatches per-op legalization, including special handling for shifts, compares, loads/stores, strict FP ops, traps, saturating/fixed-point ops, vector reductions, and target/custom opcodes.
- `LegalizeLoadOps` / `LegalizeStoreOps`: dense logic for unaligned memory expansion, trunc/ext loads/stores, endian-aware splitting of non-power-of-two widths, store promotion, and store/load custom lowering.
- `ExpandNode`, `ConvertNodeToLibcall`, `PromoteNode`: the three main fallback families. `ExpandNode` rewrites into DAG primitives, `ConvertNodeToLibcall` maps unsupported ops to `RTLIB::*`, and `PromoteNode` re-expresses operations on wider legal types.
- `FloatSignAsInt`, `getSignAsIntValue`, `modifySignAsInt`: helper path for `FCOPYSIGN`, `FNEG`, `FABS` using integer sign-bit manipulation, with a stack spill fallback when no legal same-width integer exists.
- Stack-based fallback helpers: `EmitStackConvert`, `ExpandExtractFromVectorThroughStack`, `ExpandInsertToVectorThroughStack`, `ExpandVectorBuildThroughStack`, `ExpandSCALAR_TO_VECTOR`; these convert unsupported vector/FP forms through temporary stack slots and carefully preserve chains.
- Constant lowering: `ExpandConstantFP` may shrink FP constants into narrower constant-pool entries plus `EXTLOAD` when the target allows it; `ExpandConstant` lowers integer constants via constant-pool loads.
- Libcall helpers: `ExpandLibCall`, `ExpandFPLibCall`, `ExpandFastFPLibCall`, `ExpandIntLibCall`, `ExpandDivRemLibCall`, `ExpandBitCountingLibCall`, `ExpandSincosStretLibCall`; these encode ABI-sensitive argument/result shaping, tail-call eligibility, signedness, and multi-result conventions.
- Numeric expansions visible here include custom integer↔FP lowering (`ExpandLegalINT_TO_FP`, `PromoteLegalINT_TO_FP`, `PromoteLegalFP_TO_INT`, `PromoteLegalFP_TO_INT_SAT`), `PARITY`, `ldexp`/`frexp`/`modf`, saturating arithmetic, rotates/funnel shifts, and multiword multiply/divide decompositions.

Dependencies and integration role:
- `TargetLowering` is the policy source for nearly every decision: legality queries, promotion types, custom lowering, ext/trunc store/load legality, vector helpers, libcall selection, strict FP action, atomic expansion, and specialized expander hooks (`expandABS`, `expandROT`, `expandVecReduce`, etc.).
- `SelectionDAG` is the mutation surface: node creation, updates, RAUW, stack temporaries, constant pools, token factors, strict FP node construction, and load/store emission.
- `MachineFunction` / `MachineFrameInfo` / `MachineMemOperand` / `MachinePointerInfo` matter because many expansions materialize stack objects or constant-pool memory with precise alignment and alias metadata.
- `DataLayout` and endianness are first-class inputs; many transforms split/join values differently for little vs big endian.
- `RTLIB` / runtime libcall tables integrate legalization with compiler-rt/libm style helpers when DAG-only expansion is unavailable or undesirable.

Risks and subtle points:
- Chain correctness is critical. Many helpers rewrite multi-result nodes, replace both value and chain uses, or insert `TokenFactor`s; mistakes here would silently reorder memory or strict-FP effects.
- Several paths rely on temporary stack slots and then patch cycles (`ExpandExtractFromVectorThroughStack` explicitly rewires a created cycle). This is correct but fragile.
- Strict FP handling is mixed: some ops preserve strictness, some explicitly fall back only when strict FP is disabled, and there are TODO/FIXME comments around incomplete strict-preserving expansions.
- Endianness-sensitive splitting/joining for odd-width loads/stores and FP sign extraction is easy to regress.
- Some behavior is intentionally imperfect or transitional, e.g. `POISON` lowered to `UNDEF`, comments around missing TableGen support, lack of libcalls for some ops, and places that assume legal scalar/vector element transforms.
- Promotion logic can reinterpret vectors via `BITCAST` to narrower element types of equal total width; correctness depends on target-legal intermediate vector types and exact bit-size preservation.

Study notes:
- Read this file as the operation-legalization layer after type legalization: it assumes operand/result types are already legal unless it is explicitly doing promotion or stack-based reinterpretation.
- The fastest way to understand behavior is to trace one opcode through `LegalizeOp` -> `ExpandNode` / `ConvertNodeToLibcall` / `PromoteNode`.
- Pay special attention to recurring design patterns: target query first, DAG rewrite second; stack fallback when register-level legalization is impossible; and multi-result replacement for nodes that carry chains or paired arithmetic results.
- Good anchor regions in this excerpt are the load/store legalizers, float-sign helpers, libcall builders, and the final `SelectionDAG::Legalize()` fixed-point walk, because they show the pass’s control model and most invariants.
