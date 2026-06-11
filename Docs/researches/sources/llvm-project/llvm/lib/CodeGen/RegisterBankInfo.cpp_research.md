# Research: sources/llvm-project/llvm/lib/CodeGen/RegisterBankInfo.cpp

Source group: `group-006300-4bfad6f00929`
Grouped report: `Docs/researches/groups/group-006300-4bfad6f00929_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegisterBankInfo.cpp`
- Purpose: central GlobalISel register-bank mapping engine, including bank lookup, default instruction mapping inference, cached mapping object creation, verification, and operand-repair helpers.
- Important symbols: `DefaultMappingID` / `InvalidMappingID`; `getRegBank`, `getRegBankFromConstraints`, `constrainGenericRegister`, `getInstrMappingImpl`, `getInstrPossibleMappings`; cache-backed mapping types `PartialMapping`, `ValueMapping`, `InstructionMapping`; repair helper `OperandsMapper`; debug statistics counting mapping creation/access.
- Dependencies: `MachineRegisterInfo`, `TargetRegisterInfo`, `TargetInstrInfo`, `RegisterBank`, `LLT`, `APInt`, `TargetOpcode`, and numerous LLVM ADT/hash utilities.
- Integration role: this is the shared abstraction layer between target bank descriptions and generic machine instructions; targets rely on it to infer or validate bank assignments and to materialize repaired virtual registers when remapping operands.
- Risks: mapping caches are keyed only by `hash_code` in the visible code, with no structural collision check, so correctness implicitly assumes collisions are negligible; default inference for copy-like instructions is heuristic and may reject underconstrained cases; `applyDefaultMapping` only handles single-breakdown operand mappings and repairs types after replacement.
- Study notes: read in this order: `getInstrMappingImpl` to see inference rules, then `PartialMapping`/`ValueMapping` verification invariants, then `OperandsMapper` to understand how new virtual registers are allocated and associated with original operands.
