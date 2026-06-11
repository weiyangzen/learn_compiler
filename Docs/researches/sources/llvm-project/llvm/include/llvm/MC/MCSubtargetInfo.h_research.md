# Research: sources/llvm-project/llvm/include/llvm/MC/MCSubtargetInfo.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSubtargetInfo.h`
Subtarget descriptor holds target triple, CPU/tune CPU strings, processor tables, feature bits/string, scheduling tables, itineraries, and hooks for feature toggling, schedule resolution, hw modes, and cache/prefetch properties. Its main integration role is target-specific capability/scheduling lookup for assembly, emission, and MCA; risks are that many behaviors depend on correct feature-string formatting and proper `InitMCProcessorInfo`/feature propagation, while default virtual hooks often return neutral values.
