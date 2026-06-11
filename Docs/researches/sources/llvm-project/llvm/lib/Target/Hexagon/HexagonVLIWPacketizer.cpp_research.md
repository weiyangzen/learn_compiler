# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVLIWPacketizer.cpp

Source group: `group-006516-71c5acc15916`
Grouped report: `Docs/researches/groups/group-006516-71c5acc15916_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonVLIWPacketizer.cpp`
Large Hexagon VLIW packetization pass implementation. It packetizes post-RA machine instructions using DFA resource tracking plus extensive Hexagon-specific legality, hazard, and transformation logic.

Purpose and top-level flow:
- `HexagonPacketizer` is a `MachineFunctionPass` requiring no virtual registers.
- Removes `KILL` pseudos, optionally translates TinyCore duplex instructions, packetizes each scheduling region between boundaries, translates back if needed, and finally unpacketizes solo/debug/inline-asm instructions from bundles.
- Marks functions as `FailsVerification()` due to known verifier issues.

Important configuration flags:
- `DisablePacketizer`
- `Slot1Store`
- `PacketizeVolatiles`
- `EnableGenAllInsnClass`
- `DisableVecDblNVStores`
- external `ScheduleInlineAsm`

Core classes/symbols:
- `HexagonPacketizer`
- `HexagonPacketizerList : VLIWPacketizerList`
- `reserveResourcesForConstExt` / `tryAllocateResourcesForConstExt`: constant-extender resource management.
- Numerous legality helpers: `isCallDependent`, `cannotCoexist`, `hasDeadDependence`, `hasControlDependence`, `hasRegMaskDependence`, `hasDualStoreDependence`.
- Promotion helpers: `.new`, `.cur`, new-value store, allocframe/store glue, new-value jump glue, offset rewriting.

Integration and dependencies:
- Deeply tied to `HexagonInstrInfo`, `HexagonRegisterInfo`, `HexagonSubtarget`, DFA resource tracker, scheduling DAG `SUnit`, alias analysis, branch probabilities, dominators, loops, frame info, and packet/bundle manipulation utilities.
- Adds Hexagon-specific scheduling mutations: `UsrOverflowMutation`, `HVXMemLatencyMutation`, `BankConflictMutation`.

Key behaviors:
- Supports packet-time opcode rewrites: `.new`, `.cur`, duplex translation, offset rewriting, caller-SP/callee-SP store adjustment.
- Allows selective pruning of scheduler dependencies if Hexagon packet semantics make it safe.
- Handles special cases for calls, returns, loop setup packets, predicated complement instructions, volatile/order deps, post-increment/addressing-mode restrictions, inline asm, constant extenders, and stalls against the previous packet.
- `unpacketizeSoloInstrs` deliberately pulls `INLINE_ASM` and debug instructions back out of bundles after temporary packetization.

Risks/study notes:
- This file is policy-dense; many correctness constraints are encoded as ad hoc target rules rather than a single declarative model.
- Statefulness matters: flags such as `PromotedToDotNew`, `GlueAllocframeStore`, `GlueToNewValueJump`, `ChangedOffset`, `FoundSequentialDependence` must be reset and rolled back correctly.
- Several transformations temporarily mutate instructions/opcodes/offsets and then undo them if packetization fails; rollback bugs are a major risk area.
- The pass knowingly sets `FailsVerification`, so downstream debugging should account for verifier noncompliance here.
- Memory-order handling is permissive in places (`PacketizeVolatiles`, alias-based load/store reordering); this is a critical correctness/performance study area.
