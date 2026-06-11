# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCInstrInfo.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCInstrInfo.h`
Declares ARC’s instruction-info class. It exposes the standard LLVM branch/edit/copy/stack-slot API plus ARC-specific helpers for incrementing load/store forms and physical-register immediate loading.

Important symbols:
- Holds `ARCRegisterInfo RI`.
- Adds `isPreIncrement`, `getBaseAndOffsetPosition`, and `loadImmediate`.

Integration role:
- Shared by frame lowering, register info, address-mode optimization, and MC-generated instruction metadata.
- Constructor wires ARC call-frame pseudo opcodes into the generated base class.

Study note:
- Most ARC-specific post-isel reasoning depends on these helper methods rather than inspecting raw opcodes everywhere.
