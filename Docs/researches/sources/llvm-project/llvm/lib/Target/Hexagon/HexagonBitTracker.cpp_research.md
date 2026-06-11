# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBitTracker.cpp

Source group: `group-006502-49c16b48b553`
Grouped report: `Docs/researches/groups/group-006502-49c16b48b553_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBitTracker.cpp`
- Purpose: Hexagon-specific implementation of `BitTracker::MachineEvaluator`. It symbolically evaluates machine instructions, loads, branches, subregister masks, and formal-argument extension facts.
- Important symbols/config:
  - `HexagonEvaluator` constructor builds `VRX`, mapping live-in virtual registers to sign/zero-extension metadata derived from LLVM IR argument attributes.
  - `mask`, `getPhysRegBitWidth`, and `composeWithSubRegIndex` define Hexagon register/subregister geometry, including HVX widths.
  - `evaluate(const MachineInstr&, ...)` is the core symbolic transfer function; it covers immediates, copies, arithmetic, logic, shifts, extract/insert, combines, muxes, extensions, predicate ops, and falls back to `MachineEvaluator`.
  - `evaluate(...branch...)` resolves simple conditional/unconditional branches from predicate bit 0 when known.
- Dependencies:
  - Requires `HexagonInstrInfo`, `HexagonRegisterInfo`, `HexagonSubtarget`, `MachineFrameInfo`, `MachineRegisterInfo`, IR `Function/Argument/Attributes`, and the target-independent `BitTracker` primitives like `eADD`, `eXTR`, `eSXT`, `eORL`.
  - Load evaluation depends on detailed opcode classification in `evaluateLoad`.
- Integration role:
  - This is the semantic engine used by `HexagonBitSimplify` and `HexagonLoopRescheduling` to infer exact/partial bit provenance and constants.
  - `evaluateFormalCopy` preserves ABI knowledge across live-in physical-to-virtual copies, which is important for downstream simplifications such as eliminating redundant sign/zero-extends.
- Risks:
  - Coverage is hand-maintained and partial; many opcodes fall through to conservative behavior or `TODO`.
  - Predicate width is repeatedly hardcoded as `8`; if predicate representation changes, multiple semantics become wrong together.
  - Some cases intentionally bail on globals/symbols to avoid mis-modeling mixed immediate/symbol operands, which limits optimization opportunities.
  - `getNextPhysReg` hardcodes ABI argument register order (`R0`-`R5`, `D0`-`D2`), so ABI variants must stay aligned with this logic.
- Study notes:
  - The local lambdas (`rr0`, `cop`, `lo`, `hi`, `half`, `shuffle`) make the large opcode switch much easier to read.
  - The load model is simple but important: loaded bits become self-references, then sign/zero-extension fills upper bits.
