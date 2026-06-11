# Research: sources/llvm-project/llvm/include/llvm/MC/MCSection.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSection.h`
Core MC layout model: `MCFragment` represents contiguous section pieces with typed variants (`FT_Data`, `FT_Relaxable`, alignment, DWARF, CodeView, etc.), parent-owned content/fixup/operand storage, and a tail union for per-kind metadata; `MCSection` owns subsection fragment lists, section begin/end symbols, alignment, linker-relaxable tracking, and storage arenas. Integration is central to `MCAssembler`/`MCStreamer`/`MCObjectStreamer`; risks are heavy kind-sensitive access via `assert`, tight parent-storage coupling, trivial-destructor/lifetime assumptions, and subtle fixed-vs-variable content/fixup offset rules during relaxation.
