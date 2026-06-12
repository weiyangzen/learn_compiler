# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_zec12/basic.json

## Purpose
This file defines the basic CPU-M-CF perf events for the s390 zEC12 model. It provides core cycle, instruction, L1 cache-directory, and L1 cache-penalty counters, plus problem-state equivalents.

## Important APIs/Data Structures
The file is a 12-entry JSON event array. Each object uses `Unit`, `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`, with `Unit=CPU-M-CF`. The all-state counters use event codes `0` through `5`, while problem-state counters use `32` through `37`. The event names match the common s390 basic counter vocabulary: `CPU_CYCLES`, `INSTRUCTIONS`, L1 instruction/data directory writes, L1 instruction/data penalty cycles, and `PROBLEM_STATE_*` variants.

## Control Flow
The file acts as static input to perf's PMU event table generator. At runtime, perf does name resolution from the generated table and programs the CPU-M-CF event code for the selected zEC12 event.

## Dependencies
The definitions depend on zEC12 CPU-M-CF hardware support and perf's JSON schema. The semantics of problem-state counting depend on the hardware's privilege-state tracking. The same basic names are used in other s390 model files, so cross-model consistency is also a practical dependency.

## Integration Points
These events are the base zEC12 event aliases exposed by `perf list` and accepted by `perf stat`. They also support derived analysis that needs instruction counts or L1 cache penalty data. The file pairs with zEC12 crypto, extended, and transaction files.

## Risks
The main risk is accidental divergence from other s390 basic files, especially because z196 and zEC12 have the same visible structure here. Mistakes in problem-state descriptions would lead users to compare privileged and problem-state workload behavior incorrectly.

## Test/Build Signals
Validation should confirm valid JSON, required fields, 12 entries, and consistent `CPU-M-CF` unit usage. Build success in the pmu-events generator and visibility of the basic aliases in perf output are the key signals.
