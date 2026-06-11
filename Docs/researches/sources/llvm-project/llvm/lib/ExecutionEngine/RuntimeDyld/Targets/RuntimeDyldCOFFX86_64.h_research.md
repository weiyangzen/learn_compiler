# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFX86_64.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldCOFFX86_64.h`
- Purpose: COFF/x86_64 relocation engine with support for RIP-relative relocations, image-base-relative fixups, EH-frame registration for `.pdata`, and stub generation for external references.
- Important symbols/configuration: `getImageBase`, `write32BitOffset`, `generateRelocationStub`, `processRelocationRef`, `resolveRelocation`, `finalizeLoad`, `registerEHFrames`.
- Dependencies: `RuntimeDyldCOFF`, COFF AMD64 relocation enums, COFF object APIs.
- Integration role: handles common x86_64 COFF fixups and converts external `REL32*` / `ADDR32NB` references into local stubs when needed, then registers Windows unwind metadata through the memory manager.
- Risks: `ADDR32NB` depends on sections being ordered within 2GB of synthetic `ImageBase`; the code explicitly fatal-errors if layout constraints are violated. Stub rewriting mutates the original relocation first, then repoints later fixups into the stub.
- Study notes: the 14-byte stub budget matches a short jump plus embedded 64-bit absolute target; follow `generateRelocationStub` to see how original relocations are “consumed” and replaced by stub-local `ADDR64`.
