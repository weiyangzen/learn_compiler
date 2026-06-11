# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineFunctionInfo.cpp

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonMachineFunctionInfo.cpp`
- Purpose: out-of-line support for `HexagonMachineFunctionInfo`, especially cloning and MIR YAML serialization helpers.
- Important symbols: `anchor()`, `clone`, `regToString`, `yaml::HexagonFunctionInfo` ctor, `mappingImpl`, `initializeBaseYamlFields`.
- Dependencies: `MachineRegisterInfo`, `TargetRegisterInfo`, YAML MIR mapping utilities, `printReg`.
- Integration role: preserves Hexagon per-function metadata across cloning and MIR textual serialization.
- Risks: YAML support currently only serializes `StackAlignBaseReg`; `initializeBaseYamlFields` is empty, so deserialization support appears minimal in the visible subset.
- Study notes: pair with the header to see all stored fields versus the very small subset exposed through YAML.
