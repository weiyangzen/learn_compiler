# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/floating-point.json

## Purpose

`floating-point.json` defines Alder Lake PMU events for floating-point divider activity, FP assists, SSE/AVX transition assists, FP dispatch ports, and retired FP arithmetic instruction classes. The file gives perf users and metrics a compact event source for FP throughput, vector width mix, scalar FP use, and expensive assist behavior.

It contains 22 event records. Like the other Alder Lake core event files, records are split between `cpu_core` and `cpu_atom` where the same conceptual event has different encodings or availability on the two PMU types.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Core fields are `EventName`, `BriefDescription`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `Unit`.

Important optional fields include:

- `PublicDescription`: fuller guidance for selected FP events.
- `CounterMask`: used by cycle-style events such as `ARITH.FPDIV_ACTIVE`.

The event families are:

- `ARITH.*`: floating-point divider active cycles and divider uops.
- `ASSISTS.*`: FP microcode assists and SSE/AVX mixing assists.
- `FP_ARITH_DISPATCHED.*`: dispatch distribution by execution port or vector lane class.
- `FP_ARITH_INST_RETIRED.*`: retired FP arithmetic by width and scalar/vector class.
- `MACHINE_CLEARS.*` and `UOPS_RETIRED.*`: supporting events that help explain FP-related stalls or retired micro-ops.

There are 21 unique event names across 22 records; `ARITH.FPDIV_ACTIVE` appears twice with unit-specific metadata.

## Control Flow

The file is declarative. Perf's control path is:

1. The pmu-events generator parses the JSON.
2. Entries are emitted into the Alder Lake event alias tables.
3. User-facing event names and metric expressions resolve through the generated tables.
4. Perf programs the corresponding event select, umask, counter, and counter-mask fields on the selected PMU.
5. Counts are displayed directly or fed into derived FP/vector metrics.

No logic in this file computes FLOP counts directly; it supplies raw events that metrics can combine.

## Dependencies

The file depends on perf support for hybrid PMU units `cpu_core` and `cpu_atom`. It also depends on perf preserving event records whose names overlap but whose unit-specific metadata differs.

Metric expressions in the Alder Lake metric set can use these events for groups such as `Flops`, `FpScalar`, `FpVector`, and top-down FP arithmetic categories. Counter availability depends on the underlying hardware PMU, so events with broad programmable counter lists must still be scheduled by perf's normal counter allocator.

## Integration Points

The primary integration points are `perf list` event discovery, `perf stat` direct counting, and derived FP metric groups. The `Unit` field lets metric expressions select events with syntax such as `cpu_core@...@` or `cpu_atom@...@`.

The retired arithmetic events integrate with instruction mix and FLOP-analysis metrics. Assist events integrate with pipeline and bad-speculation analysis because FP assists can inflate latency and microcode sequencing.

## Risks

The main risk is interpreting records without their PMU unit. A duplicate name with a different `Unit` is expected, not a malformed duplicate.

FP event semantics differ by width, scalar/vector class, and dispatch/retirement stage. Mixing dispatched-port events with retired-instruction events in metrics can produce misleading results if the distinction is not preserved.

Counter-mask cycle events require careful scheduling and display because they count active cycles rather than individual operations. Treating them as uop or instruction counts would be wrong.

## Test and Build Signals

Validation signals include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/alderlake/floating-point.json` succeeds.
- The file contains 22 records and 21 unique event names.
- Units are limited to `cpu_core` and `cpu_atom`.
- Representative event names include `ARITH.FPDIV_ACTIVE`, `ASSISTS.FP`, `FP_ARITH_DISPATCHED.PORT_0`, and `FP_ARITH_INST_RETIRED.256B_PACKED_DOUBLE`.
- Perf table generation should accept `CounterMask` and public descriptions without schema warnings.
- Runtime smoke checks should show the FP arithmetic and assist aliases through `perf list` on matching Alder Lake hardware.
