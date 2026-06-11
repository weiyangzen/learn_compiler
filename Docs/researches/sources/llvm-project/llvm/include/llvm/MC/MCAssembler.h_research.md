# Research: sources/llvm-project/llvm/include/llvm/MC/MCAssembler.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCAssembler.h`
Purpose: central assembler state machine for section layout, fixup evaluation, relaxation, relocation recording, and final object emission. Important symbols: `MCAssembler`, owned `Backend`/`Emitter`/`Writer`, layout state flags, `Stretch`, section/symbol registries, relocation directives, many `relax*` helpers, `Finish`, `layout`, and error buffering APIs. Dependencies: virtually all MC core types: fragments, fixups, sections, symbols, DWARF line params, backend/emitter/writer. Integration role: orchestrates the full MC object-assembly pipeline between streamers/parsers and object writers. Risks/study notes: iterative relaxation is complex and stateful; pending errors may disappear after later layout iterations; `Stretch` compensates forward displacements during relaxation, so bugs here tend to be subtle and target-specific.
