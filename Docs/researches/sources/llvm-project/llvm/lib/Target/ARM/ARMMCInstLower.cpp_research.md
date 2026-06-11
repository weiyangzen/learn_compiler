# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMMCInstLower.cpp

Source group: `group-006482-0c67b1b72eab`
Grouped report: `Docs/researches/groups/group-006482-0c67b1b72eab_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMMCInstLower.cpp`
- Purpose: lowers ARM `MachineInstr`/`MachineOperand` into MC-layer `MCInst`/`MCOperand` for assembly emission, and emits ARM XRay patchable sleds.
- Important symbols/config:
  - `ARMAsmPrinter::GetSymbolRef` handles ARM-specific symbol modifiers such as `MO_LO16`, `MO_HI16`, `MO_SBREL`, and offset folding into `MCExpr`.
  - `ARMAsmPrinter::lowerOperand` converts each machine operand kind, skipping implicit registers and register masks.
  - `LowerARMMachineInstrToMCInst` copies opcode and optionally re-encodes ARM “modified immediates” with `ARM_AM::getSOImmVal`.
  - `EmitSled` plus `LowerPATCHABLE_*` create ARM-only XRay sled sequences.
- Dependencies:
  - Depends on `ARMAsmPrinter`, `ARMMachineFunctionInfo`, `ARMAddressingModes`, `ARMMCAsmInfo`, `MCExpr` builders, and ARM target flags in `ARMII`.
  - Uses `GetARMGVSymbol`, `GetExternalSymbolSymbol`, `GetJTISymbol`, `GetCPISymbol`, `GetBlockAddressSymbol` from asm-printer infrastructure.
- Integration role:
  - This is the bridge from CodeGen machine instructions to the MC/assembler pipeline.
  - XRay sled emission consults `ARMFunctionInfo` to reject Thumb functions and records sled metadata with `recordSled`.
- Risks:
  - Wrong target-flag lowering would produce mis-relocated symbols or incorrect split-immediate expressions.
  - The immediate re-encoding path only applies to a curated opcode set; missing an opcode could emit unencoded immediates, while adding a wrong one could double-encode.
  - XRay sled support is explicitly unsupported for Thumb here and reports a diagnostic instead of emitting code.
- Study notes:
  - `lowerOperand` is mostly mechanical; the ARM-specific value is in symbol modifier handling and the “encoded immediate” special case.
  - `EmitSled` hardcodes exact instruction footprint assumptions for runtime patching.
