# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMConstantPoolValue.h

Source group: `group-006474-07abb9bd7deb`
Grouped report: `Docs/researches/groups/group-006474-07abb9bd7deb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMConstantPoolValue.h`
Purpose: declares the ARM constant-pool value hierarchy and the ARM-specific relocation/classification enums used by ARM backend codegen.

Important symbols/configuration:
- `namespace ARMCP` defines:
  - `ARMCPKind`: `CPValue`, `CPExtSymbol`, `CPBlockAddress`, `CPLSDA`, `CPMachineBasicBlock`, `CPPromotedGlobal`.
  - `ARMCPModifier`: `no_modifier`, `TLSGD`, `GOT_PREL`, `GOTTPOFF`, `TPOFF`, `SECREL`, `SBREL`.
- `ARMConstantPoolValue` extends `MachineConstantPoolValue` with ARM relocation metadata and provides:
  - type predicates like `isGlobalValue()`, `isExtSymbol()`, `isPromotedGlobal()`
  - `getExistingMachineCPValueImpl<Derived>()` template for dedup scanning
  - `equals`, `hasSameValue`, `addSelectionDAGCSEId`, `print`, `dump`.
- `ARMConstantPoolConstant` tracks `const Constant *CVal` plus a `SmallPtrSet` of promoted globals.
- `ARMConstantPoolSymbol` stores symbol text as `std::string`.
- `ARMConstantPoolMBB` stores a `MachineBasicBlock*`.

Dependencies:
- Depends on LLVM codegen constant-pool APIs, `SmallPtrSet`, `iterator_range`, RTTI helpers, and forward declarations for IR/MIR node types.
- The template dedup helper assumes constant-pool entries are ARM subclasses and alignment-compatible.

Integration role:
- This header is the ABI contract between ARM lowering/pseudo-expansion code that creates ARM constant-pool references and the later constant-island / assembly-printing machinery that consumes them.
- `classof` methods enable LLVM-style RTTI across ARM constant-pool subclasses.

Risks:
- Equality and dedup are alignment-sensitive: `getExistingMachineCPValueImpl` only matches entries with `getAlign() >= Alignment`.
- `equals(...)` only compares `LabelId`, `PCAdjust`, and `Modifier` in the base; subtype data must be checked in derived overrides.
- The type predicates are tied directly to `Kind`; any future kind additions require updating `classof` logic and sharing rules.

Study notes:
- Read this header together with `ARMConstantPoolValue.cpp`; most behavior is simple declarations here, but the important design is the split between generic ARM metadata and subtype-specific payload.
- `CPPromotedGlobal` is the unusual case: one constant payload can track multiple promoted globals via `GVars`.
