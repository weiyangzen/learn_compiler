# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfExpression.h

Source group: `group-006272-c6e35aab772c`
Grouped report: `Docs/researches/groups/group-006272-c6e35aab772c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfExpression.h`
Purpose: abstraction for building DWARF expressions independent of whether output goes into a DIE or a `.debug_loc*` entry.

Important symbols/configuration:
- `DwarfExpression` holds common state: buffered register pieces, fragment offset tracking, pending subregister masks, location kind (`Unknown/Register/Memory/Implicit`), flags (`EntryValue`, `Indirect`, `CallSiteParamValue`), DWARF version, and optional `TagOffset`.
- Virtual emission interface separates encoding sink from lowering logic: `emitOp`, integer emitters, base-type refs, temporary-buffer controls, and `isFrameRegister`.
- Public lowering API includes `setLocation`, constant emitters, `addMachineRegExpression`, `beginEntryValueExpression`, `addExpression`, `addFragmentOffset`, and `addWasmLocation`.
- Two concrete emitters are declared:
  - `DebugLocDwarfExpression` for loclists via `BufferByteStreamer`
  - `DIEDwarfExpression` for single `DW_AT_location` via `DIELoc`

Dependencies:
- Depends on `ByteStreamer`, `DIExpression`, `MachineLocation`, `TargetRegisterInfo`, `AsmPrinter`, and `DwarfCompileUnit`.

Integration role:
- This header defines the interface boundary that lets `DwarfDebug` reuse one lowering engine for two output formats.

Risks:
- The API assumes strict call sequencing: set location, emit reg/expression pieces, then `finalize`.
- Bitfield-packed state (`LocationKind`, `SavedLocationKind`, `LocationFlags`, `DwarfVersion`) is compact but not self-validating.

Study notes:
- Read alongside `DwarfExpression.cpp`; the header gives the state machine, the `.cpp` gives the opcode-selection policy.
