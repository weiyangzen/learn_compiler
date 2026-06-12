# Research: sources/linux/tools/perf/pmu-events/arch/x86/pantherlake/other.json

## Purpose

This file holds Panther Lake PMU events that do not fit cleanly into the other category files in this work item. It contains five descriptors for assists, streaming-write offcore responses, branch target buffer clears on atom, and uncore request queue fullness on core.

## Important APIs and Data Structures

The file is a JSON array of event descriptors with the standard perf metadata fields. The events are `ASSISTS.HARDWARE`, `ASSISTS.PAGE_FAULT`, `OCR.STREAMING_WR.ANY_RESPONSE`, `PREDICTION.BTCLEAR`, and `XQ.FULL`. `OCR.STREAMING_WR.ANY_RESPONSE` includes `MSRIndex` and `MSRValue`; `XQ.FULL` includes `CounterMask` to count cycles with the condition active.

## Control Flow

There is no executable control flow. Perf tooling reads these descriptors and exposes the event names under the relevant PMU units. Runtime behavior is determined by the selected unit: assist and OCR events are `cpu_core`, prediction BTCLEAR is `cpu_atom`, and XQ fullness is `cpu_core`.

## Dependencies

The descriptors depend on Panther Lake raw PMU encodings for assists, atom branch prediction events, offcore response filtering, and the core external request queue. `OCR.STREAMING_WR.ANY_RESPONSE` depends on offcore response MSRs `0x1a6,0x1a7` with filter value `0x10800`.

## Integration Points

This file integrates with perf's general event list for Panther Lake. The assist events supplement floating-point assist accounting, the OCR streaming write event supplements memory/offcore response analysis, `PREDICTION.BTCLEAR` supplements frontend branch-prediction analysis on atom, and `XQ.FULL` provides a core-side signal for uncore backpressure.

## Risks

The file mixes unrelated event domains, so category-based consumers should not infer common semantics beyond the descriptor fields. `ASSISTS.PAGE_FAULT` lacks a public description beyond its brief name. The OCR event requires exact MSR programming, and `XQ.FULL` relies on its `CounterMask` to mean cycles rather than raw occurrences.

## Test and Build Signals

The file should parse as valid JSON and pass perf pmu-events generation. `perf list` should expose all five events under their correct units. Runtime smoke tests should verify one plain assist event, the MSR-filtered streaming write OCR event, and the counter-mask based `XQ.FULL` cycle event.
