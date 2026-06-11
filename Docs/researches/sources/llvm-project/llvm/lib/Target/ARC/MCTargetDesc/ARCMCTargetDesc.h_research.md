# Research: sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCMCTargetDesc.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCMCTargetDesc.h`
Declares generated ARC MC enums and helper declarations for registers, instructions, and subtarget features.

Integration role:
- Shared include for ARC MC consumers needing symbolic opcode/register names without full backend dependencies.

Study note:
- This header is almost entirely generated-include plumbing.
