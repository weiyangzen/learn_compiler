# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYConstantPoolValue.h

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYConstantPoolValue.h`
- Purpose: declares the CSKY constant-pool value hierarchy and the `CSKYCPKind` / `CSKYCPModifier` enums that encode relocation flavor and payload kind.
- Important symbols/configuration: base `CSKYConstantPoolValue` stores `Kind`, `PCAdjust`, `Modifier`, `AddCurrentAddress`, and `LabelId`; `getExistingMachineCPValueImpl` linearly scans `MachineConstantPool` entries and deduplicates by subclass `equals`, while `classof` helpers partition subclasses by `Kind`.
- Integration, risks, study notes: this is the bridge between SelectionDAG lowering and later constant-island/asm emission logic; important risk is that base equality and CSE ID omit `Kind` and `AddCurrentAddress`, so semantically different entries can collide if payload/modifier/label happen to match.
