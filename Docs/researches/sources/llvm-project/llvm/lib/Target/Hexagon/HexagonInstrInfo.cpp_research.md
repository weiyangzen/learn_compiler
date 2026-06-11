# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonInstrInfo.cpp

Source group: `group-006512-cedc9f51e66c`
Grouped report: `Docs/researches/groups/group-006512-cedc9f51e66c_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonInstrInfo.cpp`
Purpose: main Hexagon backend implementation of `TargetInstrInfo`. It centralizes machine-instruction semantics used after instruction selection: branch analysis/insertion, stack-slot load/store detection, post-RA pseudo expansion, packetization/scheduling hooks, predication, duplex/compound instruction support, offset/extension rules, and HVX/QFP-specific helpers.

Important symbols/configuration:
- Hidden CLI toggles materially change behavior: `ScheduleInlineAsm`, `EnableBranchPrediction`, `DisableNVSchedule`, `EnableTimingClassLatency`, `EnableALUForwarding`, `EnableACCForwarding`, `BranchRelaxAsmLarge`, `UseDFAHazardRec`.
- Hardcoded encoding/range constants (`Hexagon_MEM*`, `Hexagon_ADDI_*`) drive `isValidOffset`.
- `HexagonPipelinerLoopInfo` adapts Hexagon hardware loops (`J2_loop*`, `ENDLOOP*`) to LLVM’s software pipeliner.
- `expandPostRAPseudo` is a major lowering hub for pseudos: copies, alignment, HVX spill/load/store pseudos, predicate constants, vector select/mul pseudos, crash pseudo, tailcall/jmpret pseudos, circular addressing pseudos.
- `getDuplexCandidateGroup`, `getCompoundCandidateGroup`, `getDuplexOpcode`, `getCompoundOpcode` encode TinyCore/duplex/compound pairing legality.
- QFP/HVX typing helpers at the end (`HexagonII::getRegTypeInfo`, `usesQF*`, `isQFP*`) classify qf16/qf32 vector ops.

Dependencies:
- Generated target metadata is foundational: `HexagonGenInstrInfo.inc`, `HexagonGenDFAPacketizer.inc`, `HexagonDepTimingClasses.h`.
- Relies on `HexagonRegisterInfo`, `HexagonSubtarget`, `HexagonHazardRecognizer`, LLVM machine IR classes, itineraries, packetizer, liveness helpers.
- Many legality queries are driven by TSFlags encoded in generated instruction descriptions (`PredicatedPos`, `AddrModePos`, `ExtendedPos`, etc.).

Integration role:
- Sits between generic LLVM codegen passes and Hexagon instruction encodings. Generic passes call its overrides for CFG edits, if-conversion, pipelining, bundling, latency, alias shortcuts, stack spills, and pseudo lowering.
- Implements Hexagon-specific packetization/scheduling semantics: DFA hazard recognizer, bundle legality, new-value store scheduling, `.cur`/`.new` promotion support, branch prediction reversal.
- Provides helpers consumed by Hexagon-only passes for liveness-sensitive transformations, duplex translation, memory access reasoning, and instruction sizing.

Risks:
- Several routines are intentionally conservative or partial: `SubsumesPredicate` is stubbed false, `analyzeBranch` only handles limited shapes, many assertions assume known operand layouts/opcode classes.
- Heavy dependence on exact operand positions and TSFlag encoding means generated-instruction changes can silently break logic.
- `expandPostRAPseudo` contains many architecture/version-sensitive rewrites; HVX split-load/store and subregister kill handling are easy regression points.
- Some comments document known semantic mismatches, especially floating-point USR behavior and predicated defs/liveness assumptions.
- `getInstrLatency` delegates to `getInstrTimingClassLatency`, and that helper falls back by calling `getInstrLatency` when `ItinData == nullptr`, which looks recursion-prone if ever reached with null itineraries.

Study notes:
- Best read in clusters: CFG/branch routines, spill/load-store handling, pseudo expansion, scheduling/latency, opcode classification helpers.
- Many “policy” methods are thin wrappers over TSFlags; understanding Hexagon TableGen metadata is necessary to trust predicates like `isPredicated`, `isNewValueStore`, `getAddrMode`, `getMemAccessSize`.
- The HVX sections show how wide register classes are represented as subregister pairs and why liveness helpers (`getLiveInRegsAt`, `getLiveOutRegsAt`) are needed for correct undef/kill flags.
