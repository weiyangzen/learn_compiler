# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMMachineFunctionInfo.cpp

Source group: `group-006482-0c67b1b72eab`
Grouped report: `Docs/researches/groups/group-006482-0c67b1b72eab_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMMachineFunctionInfo.cpp`
- Purpose: implementation for ARM-specific per-`MachineFunction` state initialization, YAML mapping glue, and cloning.
- Important symbols/config:
  - `yaml::ARMFunctionInfo` currently serializes only `LRSpilled`.
  - `GetBranchTargetEnforcement` gates BTI-like behavior on M-class + v7 ops plus function attribute `"branch-target-enforcement"`.
  - `GetSignReturnAddress` parses `"sign-return-address"` as `none`, `all`, or `non-leaf`.
  - `ARMFunctionInfo` constructor seeds mode/security flags from `Function` attributes and `ARMSubtarget`.
- Dependencies:
  - Uses `Function` attributes and `ARMSubtarget` feature queries.
  - `clone` delegates to `DestMF.cloneInfo<ARMFunctionInfo>(*this)`.
- Integration role:
  - This is the initialization point for backend decisions consumed later by frame lowering, low-overhead loop pass, asm printer, etc.
  - YAML hooks support MIR serialization/deserialization of at least the LR-spilled bit.
- Risks:
  - Only a subset of state is mirrored to YAML here; any MIR round-trip expectation beyond `LRSpilled` would be misplaced.
  - Security feature flags are target/attribute-gated and intentionally narrow.
- Study notes:
  - The implementation file is small because most state storage and accessors live in the header; the interesting logic is attribute interpretation.
