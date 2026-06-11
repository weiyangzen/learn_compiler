# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCMCInstLower.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCMCInstLower.h`
Declares the `ARCMCInstLower` helper. Public surface is small: construct with `MCContext` and `AsmPrinter`, then lower whole instructions or individual operands.

Integration role:
- Sits exactly on the CodeGen-to-MC boundary.
- Header exposes only generic lowering helpers; target-specific expression details stay private.

Study note:
- `MachineFunction`/`Mangler` are forward-declared but unused here.
