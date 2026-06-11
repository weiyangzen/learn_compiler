# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMConstantPoolValue.cpp

Source group: `group-006474-07abb9bd7deb`
Grouped report: `Docs/researches/groups/group-006474-07abb9bd7deb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMConstantPoolValue.cpp`
Purpose: implements ARM-specific `MachineConstantPoolValue` subclasses used to represent relocatable constant-pool payloads such as globals, external symbols, and machine basic blocks.

Important symbols/configuration:
- `ARMConstantPoolValue` stores ARM-specific relocation metadata: `LabelId`, `Kind`, `PCAdjust`, `Modifier`, `AddCurrentAddress`.
- `getModifierText()` defines textual spellings for supported modifiers like `TLSGD`, `GOT_PREL`, `TPOFF`, `SECREL`, `SBREL`.
- `hasSameValue()` in the base class only treats `CPValue` and `CPExtSymbol` as shareable when the ARM metadata matches.
- Derived classes:
  - `ARMConstantPoolConstant` wraps `Constant*`/`GlobalValue*`/promoted globals.
  - `ARMConstantPoolSymbol` wraps external symbol names.
  - `ARMConstantPoolMBB` wraps `MachineBasicBlock*`.

Dependencies:
- Built on LLVM IR entities (`Constant`, `GlobalValue`, `GlobalVariable`, `BlockAddress`) and codegen constant-pool infrastructure.
- Uses `FoldingSetNodeID` for DAG CSE identity and `dyn_cast`/`cast` for subtype matching.

Integration role:
- Factory `Create(...)` helpers are used by target lowering/pseudo expansion to request ARM-flavored constant-pool entries.
- `getExistingMachineCPValue` implementations deduplicate entries inside `MachineConstantPool`; `ARMConstantPoolConstant` additionally merges `GVars` from promoted globals when sharing an entry.
- `print()` methods encode relocation/PC-adjust semantics for MIR/debug output.

Risks:
- Sharing rules are subtle; base and derived equality must stay aligned with relocation semantics or distinct entries may be merged incorrectly.
- `print()` and modifier spelling matter for diagnostics and possibly MIR readability.
- `ARMConstantPoolConstant::print()` uses `CVal->getName()`, so anonymous constants would not carry much context in dumps.

Study notes:
- Focus on the distinction between structural identity in `equals(...)` and broader semantic compatibility in `hasSameValue(...)`.
- `AddCurrentAddress` and `PCAdjust` are the key ARM-specific fields that explain why plain LLVM constants are not enough.
