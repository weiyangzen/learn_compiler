# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBitTracker.h

Source group: `group-006502-49c16b48b553`
Grouped report: `Docs/researches/groups/group-006502-49c16b48b553_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBitTracker.h`
- Purpose: declaration of `HexagonEvaluator`, Hexagon’s `BitTracker::MachineEvaluator` specialization.
- Important symbols/config:
  - Public overrides: instruction evaluation, branch evaluation, subregister `mask`, physical register width lookup, and register-class/subregister composition.
  - Internal helpers: `getUniqueDefVReg`, `evaluateLoad`, `evaluateFormalCopy`, `getNextPhysReg`, `getVirtRegFor`.
  - `ExtType` and `RegExtMap VRX` capture ABI-driven formal parameter extension state.
- Dependencies:
  - Includes only `BitTracker.h` and `DenseMap`; forward-declares target and machine-code classes to keep compile-time coupling lower.
- Integration role:
  - This header is the contract consumed by optimization passes needing Hexagon-aware bit semantics, especially `HexagonBitSimplify.cpp`.
- Risks:
  - The public data members `MF`, `MFI`, and `TII` expose evaluator internals broadly; practical but weakly encapsulated.
  - `ExtType.Type` is a raw `char` enum surrogate rather than a scoped enum.
- Study notes:
  - Read this first if tracing how generic `BitTracker` is specialized for Hexagon; the implementation file fills in the semantics.
