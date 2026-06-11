# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfException.h

Source group: `group-006272-c6e35aab772c`
Grouped report: `Docs/researches/groups/group-006272-c6e35aab772c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfException.h`
Purpose: declarations for exception-handling streamers that emit DWARF/CFI-related unwind metadata.

Important symbols/configuration:
- `DwarfCFIException` extends `EHStreamer` and tracks per-function flags for personality, LSDA, and CFI emission plus module-level `.cfi_section` emission and a list of seen personalities.
- `ARMException` is a separate `EHStreamer` specialization with ARM-specific typeinfo emission and target-streamer access.
- `AIXException` emits AIX compat unwind tables via `emitExceptionInfoTable`.

Dependencies:
- Depends on `EHStreamer`, `AsmPrinter`, `MCDwarf`, `MachineFunction`, `GlobalValue`, and `ARMTargetStreamer`.

Integration role:
- These classes sit alongside DWARF debug emission but target EH/unwind metadata rather than source-level debug info.
- The interfaces mirror the function/module lifecycle used by `AsmPrinter`.

Risks:
- Header only shows state and contracts; behavior depends on out-of-line implementations not shown here.
- Per-function booleans imply ordering sensitivity between `beginFunction`, basic-block section boundaries, and `endFunction`.

Study notes:
- Useful as a boundary marker: DWARF debug info and DWARF EH share the `AsmPrinter` lifecycle but are separate subsystems.
