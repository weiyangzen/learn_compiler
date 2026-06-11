# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonInstrInfo.h

Source group: `group-006512-cedc9f51e66c`
Grouped report: `Docs/researches/groups/group-006512-cedc9f51e66c_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonInstrInfo.h`
Purpose: declaration surface for Hexagon’s `TargetInstrInfo` specialization. It exposes both LLVM override points and a large Hexagon-private query/manipulation API used by backend passes.

Important symbols/configuration:
- Stores `const HexagonRegisterInfo RegInfo` and `const HexagonSubtarget &Subtarget`, so most behavior is subtarget-sensitive.
- `BundleAttribute::memShufDisabledMask` is the only explicit local bundle metadata bit exposed here.
- Public API is large and grouped into:
  - LLVM overrides: branch handling, if-conversion profitability, spill/reload, pseudo expansion, predication, scheduling, hazard recognizer, latency, alias shortcuts, serialization of operand flags.
  - Hexagon-specific classifiers and transformers: `.new`/`.cur`, duplex/compound, offset validation, timing classes, bundle flags, duplex translation, QFP classification, addressing-mode conversions.

Dependencies:
- Includes `HexagonBaseInfo.h`, `HexagonRegisterInfo.h`, generated `HexagonGenInstrInfo.inc`, and LLVM machine-codegen headers.
- Forward-declares most heavyweight LLVM classes to keep header load smaller.

Integration role:
- This is the contract used by the rest of the Hexagon backend. Other passes can ask instruction-level questions without duplicating TSFlag decoding or opcode tables.
- The override list shows where Hexagon diverges from generic LLVM behavior: packetization-aware scheduling, hardware loop modeling, predicated forms, stack slot patterns, and MIR target-flag serialization.

Risks:
- API breadth is high; many methods are tightly coupled to exact opcode families and generated helpers. Refactors in TableGen or register classes can invalidate call sites indirectly.
- Some methods expose low-level backend concepts without stronger type wrappers (`short` opcode converters, raw `unsigned` TSFlag-derived properties), which makes misuse easier.
- Several helpers return “best effort” or policy choices rather than formal proofs, so downstream users must understand their conservatism.

Study notes:
- The header is a useful index for the `.cpp`: scan declarations to map the backend’s concerns before reading implementations.
- The naming convention is consistent: `is*` for classifiers, `get*Op*` for opcode rewrites, `changeAddrMode_*` for opcode-family transforms, `translateInstrsForDup` for TinyCore duplex lowering.
