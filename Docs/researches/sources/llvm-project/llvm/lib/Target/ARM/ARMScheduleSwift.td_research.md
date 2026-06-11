# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleSwift.td

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleSwift.td`
- Provides the Apple Swift scheduling model, but also keeps legacy itinerary-style support (`FuncUnit` definitions) because older schedulers are still in play; the machine model is 3-issue with a 45-entry micro-op buffer and incomplete overlap checking disabled.
- Important symbols are the pipe resources (`SwiftUnitP0/P1/P2/Div`), fast-immediate-shift predicate `IsFastImmShiftSwiftPred`, predicated/unpredicated `SchedWriteVariant`s, and large `InstRW` coverage for integer, SIMD, VFP, VLDM/VSTM, and structure load/store patterns.
- Its role is both cost model and scheduler input for Swift-tuned ARM codegen; risks are explicitly documented by many `FIXME`s, `CompleteModel = 0`, and the coexistence of legacy itinerary assumptions with newer machine-scheduler modeling.
