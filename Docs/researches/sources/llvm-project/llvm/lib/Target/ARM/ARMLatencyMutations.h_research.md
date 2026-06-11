# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMLatencyMutations.h

Source group: `group-006481-b86f04d057a8`
Grouped report: `Docs/researches/groups/group-006481-b86f04d057a8_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMLatencyMutations.h`

Purpose: declaration of the ARM scheduler-mutation interface and shared helper base used by subtarget-specific latency override implementations.

- Important symbols/configuration: abstract `ARMOverrideBypasses : ScheduleDAGMutation` with `apply()` plus protected helpers for bidirectional latency updates, output-dependence zeroing, bundle assumptions, and memory RAW hazard detection; factory `createARMLatencyMutations`.
- Dependencies: `MachineScheduler.h`, `ScheduleDAGMutation.h`, forward declarations for `AAResults`, `ARMBaseInstrInfo`, `ARMSubtarget`.
- Integration role: lightweight interface layer between ARM target machine scheduler setup and the implementation in `ARMLatencyMutations.cpp`.
- Risks: comment says `createARMLatencyMutation` while the actual symbol is `createARMLatencyMutations`; that mismatch is documentation-only but easy to copy incorrectly. The base class stores raw pointers (`TII`, `AA`, `DAG`) and assumes the scheduler infrastructure owns lifetimes correctly.
- Study notes: small file; read only to understand API shape and helper responsibilities before diving into the `.cpp`.
