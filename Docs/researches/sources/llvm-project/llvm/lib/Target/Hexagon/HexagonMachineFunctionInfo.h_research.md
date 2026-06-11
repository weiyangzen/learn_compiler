# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineFunctionInfo.h

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineFunctionInfo.h`
- Purpose: declares Hexagon target-specific `MachineFunctionInfo` state plus YAML serialization structure.
- Important symbols: packet flags `Hexagon::StartPacket` / `EndPacket`; fields for `SRetReturnReg`, `StackAlignBaseReg`, varargs frame indices, `HasClobberLR`, `HasEHReturn`, and `PacketInfo`; accessors/mutators; nested `yaml::HexagonFunctionInfo`.
- Dependencies: `MIRYamlMapping.h`, `MachineFunction.h`, STL `std::map`.
- Integration role: shared target state for ABI lowering, stack/frame handling, packet boundary bookkeeping, and MIR I/O.
- Risks: several integer frame-index members are default-uninitialized in the visible declaration; correctness therefore depends on every user setting them before read. `PacketInfo` keys raw `MachineInstr*`, so stale entries are possible if users do not manage instruction lifetime carefully.
- Study notes: packet boundary tags likely interact with packetizer/scheduler/emitter stages; search for `isStartPacket`/`isEndPacket` users when tracing bundling semantics.
