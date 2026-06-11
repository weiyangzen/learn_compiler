# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegisterBankInfo.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegisterBankInfo.h`
This is the main register-bank mapping API for GlobalISel. Important symbols are nested mapping types (`PartialMapping`, `ValueMapping`, `InstructionMapping`, `OperandsMapper`), caching tables for uniqued mappings, bank queries/cost hooks (`getRegBank`, `copyCost`, `getBreakDownCost`, `getInstrMapping`, `getInstrAlternativeMappings`, `applyMapping`), and target override points like `getRegBankFromRegClass`/`applyMappingImpl`; dependencies include `Register`, `RegisterBank`, `LowLevelType`, MRI/TRI/TII, and `MachineIRBuilder`. Integration role: target-independent and target-specific negotiation layer for assigning operands/instructions to banks and materializing those choices in MIR. Risks/study notes: many APIs assume verified mappings and live `MachineFunction` attachment, default mapping only handles one-register-per-operand cases, and a lot of uniquing/caching uses hash-based ownership that matters for correctness and compile-time.
