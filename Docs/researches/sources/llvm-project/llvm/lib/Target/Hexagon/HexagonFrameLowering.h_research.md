# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonFrameLowering.h

Source group: `group-006507-b908386f7cf7`
Grouped report: `Docs/researches/groups/group-006507-b908386f7cf7_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonFrameLowering.h`
- Purpose: declares the Hexagon-specific `TargetFrameLowering` contract and exposes the stack-frame policy used by the `.cpp`.
- Key public contract:
  - Overrides LLVM frame-lowering hooks such as `emitPrologue`, `determineCalleeSaves`, `getFrameIndexReference`, `assignCalleeSavedSpillSlots`, and call-frame pseudo elimination.
  - `emitEpilogue` is intentionally empty because epilogue insertion is folded into `emitPrologue`.
  - `hasReservedCallFrame` and `targetHandlesStackFrameRounding` both return `true`, matching the target’s “allocate once” stack strategy.
- Important configuration/data:
  - `FirstVarArgSavedReg` tracks the first incoming arg register that may need vararg save-area handling.
  - `getCalleeSavedSpillSlots` defines the fixed ABI offsets for `R16-R27` and `D8-D13`.
- Private helper surface mirrors the implementation structure: alloca expansion, CSR spill/restore insertion, CFI insertion, spill-macro lowering, spill-slot optimization, shrink-wrap selection, and spill/restore helper selection.
- Dependencies: `Hexagon.h`, `HexagonBlockRanges.h`, `HexagonMCTargetDesc.h`, LLVM `MachineFrameInfo`/`TargetFrameLowering`, and Hexagon register/instruction classes referenced in method signatures.
- Risks: the header exposes several target guarantees that generic LLVM code will trust; in particular, the “reserved call frame” and “centralized epilogue in prologue hook” behavior makes this target less conventional than many backends.
- Study notes: use this file as the index for the `.cpp`; the overridden virtuals show which behaviors are target-visible and which helpers are internal implementation details.
