# Research: sources/llvm-project/llvm/include/llvm/MCA/CustomBehaviour.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/CustomBehaviour.h`
Defines MCA extension points: `InstrPostProcess` for per-instruction mutation after lowering, `CustomBehaviour` for target-specific hazards and extra views, `Instrument`/`LatencyInstrument` for encoded annotations, and `InstrumentManager` for turning instruments into scheduling-class or descriptor customizations. Integration role is target-side correction/augmentation of schedule-model limits; risks are silent fallback defaults (`supportsInstrumentType`, ignored instruments, no-op hazard checks) unless backends override them.
