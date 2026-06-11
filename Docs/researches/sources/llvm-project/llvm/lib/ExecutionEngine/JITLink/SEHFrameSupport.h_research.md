# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/SEHFrameSupport.h

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/SEHFrameSupport.h`
Adds a small pass, `SEHFrameKeepAlivePass`, that ensures SEH frame blocks keep referenced code/data blocks alive by inserting `Edge::KeepAlive` edges. It looks up a named SEH section, creates a dummy anonymous symbol per frame block, collects defined edge targets, and adds keep-alives to those blocks. Dependencies are `LinkGraph`, `SetVector`, and generic symbol/edge APIs. Risks/study notes: it intentionally over-approximates by treating every defined target block as a parent, including unwind info blocks; the comment notes this may add unnecessary edges but is acceptable because dead-by-default unwind blocks should not reverse liveness.
