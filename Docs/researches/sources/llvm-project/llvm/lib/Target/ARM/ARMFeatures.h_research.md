# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMFeatures.h

Source group: `group-006475-21a4eff0399c`
Grouped report: `Docs/researches/groups/group-006475-21a4eff0399c_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMFeatures.h`
Purpose: shared ARM CodeGen/MC helper declarations for feature-sensitive instruction checks, currently centered on determining whether a Thumb instruction is eligible to appear inside an ARMv8 IT block.

Important symbols/configuration:
- `template<typename InstrType> bool IsCPSRDead(const InstrType *Instr);`: declaration only; implementation is elsewhere and abstracts over `MachineInstr`/`MCInst`.
- `template<typename InstrType> inline bool isV8EligibleForIT(const InstrType *Instr)`: hardcoded opcode whitelist with operand/flag checks.
- Uses opcode classes from `ARM::...` and inspects specific operand indices to reject PC-using forms and require dead CPSR where relevant.

Dependencies:
- `MCTargetDesc/ARMMCTargetDesc.h` for opcode/register enum definitions.
- Any `InstrType` must provide `getOpcode()` and `getOperand()` in the same style as `MachineInstr`/`MCInst`.

Integration role:
- Encodes ARMv8 IT-block legality policy in one place shared by MC and codegen layers.
- Helps later passes/assemblers/disassemblers decide whether legacy Thumb instructions remain acceptable under ARMv8 constraints.

Risks:
- The logic is entirely opcode-list driven; new opcodes or changed operand layouts require manual updates here.
- Operand index assumptions are brittle, especially for “conditionally deprecated” instructions checking `getOperand(0/1/2)`.
- Correctness depends on `IsCPSRDead` matching the actual instruction form and flag semantics.

Study notes:
- The split between “always OK”, “OK only if CPSR is dead”, and “OK unless PC is referenced” reflects ARMv8 tightening of IT usage rather than generic predication rules.
- Because this is templated over both `MachineInstr` and `MCInst`, it is part policy layer and part API contract.
