# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_z196/basic.json

## Purpose
This file defines the basic CPU-M-CF event set for the s390 z196 model. It provides perf aliases for core execution, instruction, cache-directory, and cache-penalty counters in both all-state and problem-state forms.

## Important APIs/Data Structures
The file contains 12 event objects. Every entry has `Unit`, `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`, with `Unit` set to `CPU-M-CF`. The first six counters cover `CPU_CYCLES`, `INSTRUCTIONS`, `L1I_DIR_WRITES`, `L1I_PENALTY_CYCLES`, `L1D_DIR_WRITES`, and `L1D_PENALTY_CYCLES`. The remaining six mirror these concepts for problem-state execution with event codes `32` through `37`.

## Control Flow
The file is loaded as static PMU event metadata. During build, perf's generator turns the JSON entries into event lookup tables. During use, a perf command requesting one of these aliases maps to the corresponding CPU-M-CF event code.

## Dependencies
The file depends on z196 CPU-M-CF support and the perf pmu-events schema. The problem-state counters depend on hardware privilege-state accounting. Any metrics or user scripts that refer to basic aliases rely on these stable names.

## Integration Points
The aliases are foundational for z196 perf measurement. They integrate with `perf list`, `perf stat`, and any derived analysis that needs cycle, instruction, L1 directory-write, or L1 penalty counts. They also provide a naming baseline shared with other s390 model files such as zec12.

## Risks
Because these are basic counters, any change to alias spelling has broad user impact. The all-state and problem-state names are intentionally similar, so accidental substitution can change interpretation substantially. Event-code strings are decimal, and tooling should not assume hexadecimal formatting.

## Test/Build Signals
Checks should confirm valid JSON, exactly 12 records, required fields on every object, unique names and codes, and `Unit=CPU-M-CF`. A successful perf pmu-events build and visible aliases in generated `perf list` output are the main integration signals.
