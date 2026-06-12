# Research: sources/linux/tools/perf/trace/beauty/tracepoints/x86_msr.c

## Purpose
Maps x86 MSR tracepoint register numbers to readable MSR names.

## Important APIs/Data Structures
Uses generated `x86_msr_array.c` style tables and perf strarray formatting helpers.

## Control Flow
The formatter indexes the generated table by MSR number and prints a symbolic name when present, falling back to numeric output for unknown registers.

## Dependencies
Depends on x86 MSR definitions gathered by the companion shell script and perf beauty helpers.

## Integration Points
Integrated into perf tracepoint display for x86 MSR read/write events.

## Risks
MSR definitions are numerous and architecture/model-specific; missing entries are expected for newer or uncommon registers.

## Test/Build Signals
Build signal is generated table compilation. Runtime signal is named MSRs in x86 MSR tracepoints.
