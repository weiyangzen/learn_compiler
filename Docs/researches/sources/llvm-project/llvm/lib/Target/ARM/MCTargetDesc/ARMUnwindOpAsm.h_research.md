# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMUnwindOpAsm.h

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMUnwindOpAsm.h`
- Purpose: declaration of the small stateful helper that accumulates ARM EHABI unwind opcodes before final packing.
- Key data members: `Ops` stores emitted bytes, `OpBegins` records boundaries between logical emitted opcode groups, and `HasPersonality` tracks whether an explicit personality routine was requested.
- Public API: `Reset`, `setPersonality`, `EmitRegSave`, `EmitVFPRegSave`, `EmitSetSP`, `EmitSPOffset`, `EmitRaw`, and `Finalize`.
- Internal helpers: `EmitInt8`, `EmitInt16`, `emitBytes` append encoded opcodes and update `OpBegins`.
- Dependencies: only ADT containers and fixed-width types in the header; implementation-specific EHABI knowledge stays in the `.cpp`.
- Integration role: reusable utility class used by unwind/emission code without exposing EHABI byte-packing details everywhere.
- Risks: correct `OpBegins` maintenance is essential because `Finalize` relies on those segment boundaries when reversing emission order.
- Study notes: compact header; most semantics live in the `.cpp`. The shape of the API makes it clear this object is meant for one unwind record at a time, with explicit `Reset` after `Finalize`.
