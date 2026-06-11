# Research: sources/llvm-project/llvm/include/llvm/MC/MachineLocation.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MachineLocation.h`
Tiny value type for machine-frame locations: either a direct register or an indirect register-based location, plus `VirtualFP` sentinel for abstract frame pointer use. There is almost no policy here; the main note is that “indirect” is encoded only by a boolean on the same register number.
