# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelDAGToDAG.h

Source group: `group-006509-b1e2ad9f18a9`
Grouped report: `Docs/researches/groups/group-006509-b1e2ad9f18a9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonISelDAGToDAG.h`
- Purpose: declaration of `HexagonDAGToDAGISel` and its legacy pass wrapper.
- Important symbols/config: caches `HST`, `HII`, `HRI` per function; overrides `runOnMachineFunction`, `ComplexPatternFuncMutatesDAG`, `PreprocessISelDAG`, `emitFunctionEntryCode`, `Select`, and inline-asm memory selection; declares all custom selectors and preprocessing helpers, plus address-rebalancing state maps `RootWeights`, `RootHeights`, `GAUsesInFunction`.
- Dependencies: extends `SelectionDAGISel`, includes target machine/subtarget headers, and pulls in generated selector declarations via `HexagonGenDAGISel.inc`.
- Integration role: public contract for the large selector implementation; `runOnMachineFunction` refreshes subtarget pointers each invocation and always returns `true` after `SelectionDAGISel::runOnMachineFunction`, followed by `updateAligna()`.
- Risks: the class exposes many narrowly specialized helpers, so behavior is distributed and easy to couple accidentally. `ComplexPatternFuncMutatesDAG()` returning `true` is important: callers/pattern authors must assume complex pattern matching may rewrite the DAG mid-selection.
- Study notes: use the header as an index. The presence of HVX-specific helpers, intrinsic selectors, and address-tree machinery signals that this selector is not just pattern-generated; substantial target logic lives in handwritten C++.
