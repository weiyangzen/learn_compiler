# Research: sources/llvm-project/llvm/lib/MC/MCGOFFStreamer.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCGOFFStreamer.cpp`
`MCGOFFStreamer` is the GOFF object streamer for z/OS-style output. It finalizes the writer’s root SD from the text section, ensures nested GOFF sections are registered in parent-first order in `changeSection()`, enforces one label per PR section in `emitLabel()`, and forwards symbol attributes to `MCSymbolGOFF`. Integration is narrow but format-critical; the visible risk is strict PR-section semantics and the dependence on section-parent chains being correct.
