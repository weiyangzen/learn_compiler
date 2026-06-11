# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleV6.td

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleV6.td`
- Encodes legacy ARMv6/ARM1176 itineraries using `ProcessorItineraries` and a single functional unit (`V6_Pipe`), not the newer `SchedMachineModel` style.
- The important data is the dense set of `InstrItinData<IIC_*>` records: each ties an itinerary class to stage counts and operand-cycle arrays for ALU, loads/stores, multiply, branch, and VFP operations, with comments calling out assumptions like RunFast-mode FP behavior.
- This integrates with itinerary-based latency queries in older scheduling paths; the main study point is the operand-cycle arrays, and the main risk is that the model is coarse, single-pipe, and inherently less expressive than newer per-resource sched models.
