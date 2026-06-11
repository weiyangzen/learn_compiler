# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFF_x86_64.cpp

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/COFF_x86_64.cpp`
Provides x86_64-specific COFF JITLink support. Main pieces are the COFF edge-kind enum (`PCRel32`, `Pointer32NB`, `Pointer64`, `SectionIdx16`, `SecRel32`), `COFFLinkGraphBuilder_x86_64::addSingleRelocation`, `COFFLinkGraphLowering_x86_64`, and the top-level `createLinkGraphFromCOFFObject_x86_64` / `link_COFF_x86_64`. Integration role: it translates raw AMD64 COFF relocation records into graph edges, then lowers them into generic x86_64 edge kinds before fixups. Risks/study notes: unsupported relocations hard-fail, `SECREL` against non-defined symbols is skipped rather than modeled, `__ImageBase` is synthesized on demand for `ADDR32NB`, and section-index relocations create ad hoc absolute symbols.
