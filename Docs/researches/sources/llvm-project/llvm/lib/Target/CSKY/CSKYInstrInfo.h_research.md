# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo.h

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrInfo.h`
- Purpose: declares the CSKY instruction-info API surface used by the rest of the backend.
- Important symbols/configuration: exposed overrides cover stack-slot recognition, spill/load emission, physical-register copying, branch insertion/removal/analysis, condition reversal, destination-block extraction, and instruction sizing; target-specific helpers are `getGlobalBaseReg` and `movImm`.
- Integration, risks, study notes: this header shows which backend subsystems rely on `CSKYInstrInfo` rather than directly pattern-matching opcodes; when tracing a frame, branch, or PIC-materialization issue, most paths eventually come through one of these declarations.
