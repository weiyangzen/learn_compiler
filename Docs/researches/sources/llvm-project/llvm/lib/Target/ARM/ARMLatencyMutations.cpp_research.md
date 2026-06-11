# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMLatencyMutations.cpp

Source group: `group-006481-b86f04d057a8`
Grouped report: `Docs/researches/groups/group-006481-b86f04d057a8_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMLatencyMutations.cpp`

Purpose: scheduler mutation logic that adjusts inter-instruction latencies for specific ARM microarchitectures when table-based itineraries/read-advances are not expressive enough.

- Important symbols/configuration: `InstructionInformation` precomputes per-opcode traits (`HasBRegAddr`, `IsMultiply`, `ProducesDP`, `ConsumesSP`, `AddressOpMask`, etc.); `ARMOverrideBypasses` utilities (`setBidirLatencies`, `zeroOutputDependences`, `makeBundleAssumptions`, `memoryRAWHazard`); subtarget-specific mutators `CortexM7Overrides`, `M85Overrides`, `CortexM55Overrides`; `createARMLatencyMutations()` dispatches by subtarget.
- Dependencies: `ScheduleDAGInstrs`, `SUnit`, `SDep`, `AAResults`, `ARMSubtarget`, `ARMBaseInstrInfo`, `Thumb2InstrInfo`; opcode knowledge from `ARM::...`; scheduler model data via `MCSchedClassDesc` for M85 mixed-width FP bypass decisions.
- Integration role: post-processes the scheduler DAG to better model hardware bypasses and hazards, especially for M-profile cores. This directly affects instruction ordering quality without changing selected opcodes.
- Risks: the global static `II` cache is reused across override classes; it assumes one compatible opcode-information instance is sufficient. Large hardcoded opcode lists are brittle and can lag new instructions. Many latency tweaks depend on operand positions and subregister conventions, so operand-layout changes in instruction defs can invalidate assumptions.
- Study notes: M7 focuses on load/multiply/divide/addressing/predicate hazards; M85 adds MVE and mixed-width FP bypass modeling; M55 only patches horizontal-reduction latency. `modifyMixedWidthFP()` is the densest logic and worth tracing with real register/subreg examples.
