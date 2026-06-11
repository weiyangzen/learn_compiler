# Research: sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOReader.h

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/MachO/MachOReader.h`
- Purpose: declares the Mach-O reader abstraction and the concrete `MachOReader`.
- Important symbols: abstract `Reader::create()`, `MachOReader` private staged readers (`readHeader`, `readLoadCommands`, `readLinkData`, etc.), and stored `const object::MachOObjectFile &MachOObj`.
- Dependencies/integration: depends on `MachOObject.h`, `llvm/Object/MachO.h`, and objcopy Mach-O public types; writer/layout code consume the populated `Object`.
- Risks/study notes: `readCodeSignature` is declared but not implemented/used in the visible `.cpp`, suggesting stale API surface or split responsibility with writer-side regeneration.
