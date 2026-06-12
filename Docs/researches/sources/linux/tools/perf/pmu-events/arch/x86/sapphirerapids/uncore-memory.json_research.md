# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-memory.json

## Purpose

This file is the Sapphire Rapids uncore memory PMU event table used by Linux `perf`. It describes 403 memory-controller and HBM-related uncore events so perf can expose stable symbolic event names instead of requiring users to enter raw unit, event code, mask, filter, and counter encodings. The table is data-only JSON: it contributes event metadata to the generated/compiled PMU event database, not executable logic.

## Important APIs/data structures

The top-level structure is an array of event objects. Important fields are `EventName`, `EventCode`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, and `PerPkg`; many entries also carry `UMask`, `PortMask`, `FCMask`, and `Experimental`. The event units are `M2HBM` with 175 entries, `MCHBM` with 67 entries, and `iMC` with 161 entries. Event names use perf's Intel uncore naming convention, including families such as `UNC_M2HBM_*`, `UNC_MCHBM_*`, and `UNC_M_*`.

## Control flow

There is no runtime control flow in this file. During perf's build and event-discovery flow, pmu-events tooling parses the JSON array, validates required fields, and folds each object into the architecture-specific event tables. At runtime, `perf list` and event resolution look up these entries by `EventName`, then translate the selected symbolic event into the target uncore PMU unit with its code, mask, filter, and package scope.

## Dependencies

The file depends on the pmu-events JSON schema accepted by Linux perf tooling, plus Sapphire Rapids uncore PMU naming and encoding conventions. It is coupled to the `arch/x86/sapphirerapids` event-map selection for CPUs identified as Sapphire Rapids and to perf support for uncore unit names such as `M2HBM`, `MCHBM`, and `iMC`. The optional filter fields depend on perf and kernel PMU support for port and filter-mask attributes.

## Integration points

The primary integration points are `perf list`, `perf stat -e`, and any tool that consumes perf's generated PMU event tables. Users can request memory, HBM, directory, read/write, WPQ, and iMC traffic events by symbolic name. The `PerPkg` field marks package-scoped uncore events, which affects aggregation and display when a system has multiple sockets or packages.

## Risks

Most entries are marked `Experimental`, so downstream tooling should treat their availability and semantics as less stable than ordinary core events. Unit names and filters must match the kernel PMU device attributes exactly; a mismatch can make an event visible but unusable. The table is large and repetitive, so copy/paste mistakes in event codes, masks, or descriptions are a realistic maintenance risk. HBM-specific events may not apply to every Sapphire Rapids SKU.

## Test/build signals

Useful signals are successful JSON parsing, successful pmu-events generation during the perf build, and visibility in `perf list` on a Sapphire Rapids system. Runtime validation should include `perf stat` smoke tests for representative `UNC_M2HBM_*`, `UNC_MCHBM_*`, and `UNC_M_*` events, checking that unsupported SKU-specific events fail cleanly rather than corrupting neighboring event aliases.
