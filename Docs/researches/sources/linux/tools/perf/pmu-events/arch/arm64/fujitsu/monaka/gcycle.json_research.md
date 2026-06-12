# Research: sources/linux/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/gcycle.json

## Purpose
`gcycle.json` defines 19 Fujitsu Monaka perf PMU table entries for global and frequency-level cycle counters. In this file the entry mix is 19 raw/core events, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `BriefDescription`, `EventCode`, `EventName`. Important names from the start of the table are:

- `GCYCLES` uses event code `0x0880`: This event counts the number of cycles at 100MHz..
- `FL0_GCYCLES` uses event code `0x0890`: This event counts the number of cycles where the measured core is staying in the Frequency Level 0..
- `FL1_GCYCLES` uses event code `0x0891`: This event counts the number of cycles where the measured core is staying in the Frequency Level 1..
- `FL2_GCYCLES` uses event code `0x0892`: This event counts the number of cycles where the measured core is staying in the Frequency Level 2..
- `FL3_GCYCLES` uses event code `0x0893`: This event counts the number of cycles where the measured core is staying in the Frequency Level 3..
- `FL4_GCYCLES` uses event code `0x0894`: This event counts the number of cycles where the measured core is staying in the Frequency Level 4..

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. At runtime perf exposes the resulting names as selectable events; the kernel PMU driver programs the encoded raw or architectural event selected by the user.

## Dependencies
The table depends on implementation-defined numeric event encodings. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for Fujitsu Monaka. Its event names become `perf list` aliases and `perf stat -e` selectors for the matching CPU or PMU. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
