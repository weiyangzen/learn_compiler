# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/floating_point.json

## Purpose
This file defines 13 Power10 floating-point PMU events. It tracks completed floating-point operations by width and type, including scalar, vector, VMX, VSX, binary, decimal, Quad Processing eXtension, and fused multiply-add categories.

## Important APIs/data structures
The JSON objects use `EventName`, `EventCode`, and `BriefDescription`. Event names include `PM_FLOP_CMPL`, `PM_1FLOP_CMPL`, `PM_4FLOP_CMPL`, `PM_FMA_CMPL`, `PM_SCALAR_FLOP_CMPL`, `PM_VECTOR_FLOP_CMPL`, `PM_VMX_CMPL`, `PM_VSX_CMPL`, `PM_VSU0_1FLOP_CMPL`, `PM_VSU1_1FLOP_CMPL`, `PM_BIN_FLOP_CMPL`, `PM_DFP_FLOP_CMPL`, and `PM_QPX_FLOP_CMPL`.

## Control flow
Perf generation imports this file into Power10 event tables. Runtime perf aliases map these floating-point names to event codes so users can count completed floating-point work and categorize numeric instruction throughput.

## Dependencies
The file depends on Power10 PMU encodings and on the processor's floating-point/vector facility terminology. It also overlaps with compatibility alias `PM_FLOP_CMPL`, so generated alias resolution must handle common names consistently.

## Integration points
These events integrate with Power10 performance analysis of scientific, numeric, vector, and decimal floating-point workloads. They can be paired with cycle, instruction, frontend, and memory events to separate compute throughput limits from feed or memory limits.

## Risks
Floating-point category names may overlap or aggregate differently, so users can misread subcategory sums as mutually exclusive unless hardware documentation confirms that. Incorrect event codes would directly corrupt FLOP-rate analysis.

## Test/build signals
Signals include JSON validation, no duplicate conflicts with compatibility events, and generated Power10 table compilation. Runtime checks include `perf stat` on scalar and vector floating-point microbenchmarks and comparison against expected operation classes.
