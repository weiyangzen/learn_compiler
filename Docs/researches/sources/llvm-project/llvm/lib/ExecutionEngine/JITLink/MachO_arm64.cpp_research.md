# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/MachO_arm64.cpp

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/MachO_arm64.cpp`
Provides the Mach-O/arm64 frontend: a target-specific `MachOLinkGraphBuilder_arm64`, relocation decoding, arm64 edge creation, default link pipeline assembly, compact-unwind integration, and arm64e pointer-auth support. Important symbols are `MachOARM64RelocationKind`, `getRelocationKind`, `parsePairRelocation`, `addRelocations`, `buildTables_MachO_arm64`, `applyPACSigningToModInitPointers`, and `link_MachO_arm64`; relocations are translated into generic `aarch64::*` edge kinds. Dependencies span `MachOLinkGraphBuilder`, `aarch64.h`, DWARF/EH helpers, compact-unwind support, and Orc Mach-O section-name constants. Risks/study notes: relocation validation is strict on opcode/addend encoding, paired addend/SUBTRACTOR handling mutates iterator flow, anonymous pointer relocations resolve by section-address search, and arm64e signing assumes encoded high-bit layout plus limited addend space in `__mod_init_func`.
