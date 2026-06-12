# Research: sources/linux/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/pipeline.json

## Purpose
This JSON file defines 9 PMU event records for AmpereOneX, focused on frontend/backend pipeline stalls, speculation, retire, and issue behavior. It gives perf the event aliases and raw encodings needed for users to request these counters by name.

## Important APIs/Data Structures
Important data fields are drawn from `ArchStdEvent, BriefDescription, Errata, EventCode, EventName, PublicDescription`. It contains 7 architecture-standard aliases, 2 raw named events, and 2 records with explicit `EventCode` values. Representative entries are `STALL_FRONTEND, STALL_BACKEND, STALL, STALL_SLOT_BACKEND, STALL_SLOT_FRONTEND, STALL_SLOT, STALL_BACKEND_MEM, STALL_FRONTEND_TLB`.

## Control Flow
There is no executable control flow. The perf PMU event build tooling parses the JSON array, validates the object fields, and folds each event into generated lookup tables consumed by commands such as `perf list`, `perf stat`, and `perf record -e`.

## Dependencies
This file depends on the perf PMU JSON schema, shared Arm architecture standard event definitions, hardware-specific event encodings.

## Integration Points
Integration is by path placement under the arm64 PMU events tree: the directory identifies the vendor/model or system PMU, while this filename contributes the topical event group shown by perf. Generated tables use these records for event lookup, descriptions, grouping, and metric display.

## Risks
The main risk is schema drift or incorrect event naming: malformed fields, duplicate names, bad encodings, or mismatches with the hardware PMU documentation can make perf expose misleading counters. Architecture-standard aliases also rely on the shared standard event definitions remaining compatible. The file also marks errata metadata `Errata AC03_CPU_29`, so consumers must preserve that field rather than treating it as decoration.

## Test/Build Signals
Useful signals are successful JSON parsing, pmu-events table generation, and `perf list` showing the representative names on a matching PMU. Metric files additionally need expression validation against the same catalog; event files need generated aliases and raw encodings to appear without duplicate-name or unknown-field warnings.
