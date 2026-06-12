# Research: sources/linux/tools/perf/pmu-events/arch/arm64/nvidia/t410/exception.json

## Purpose
`exception.json` defines 15 NVIDIA T410 perf PMU table entries for exception-taking and exception-return counters. In this file the entry mix is 15 architectural aliases, making it a data-only contract between the vendor event descriptions and perf's generated event/metric catalog.

## Important APIs and Data Structures
The JSON array uses these fields across its entries: `ArchStdEvent`, `PublicDescription`. Important names from the start of the table are:

- `EXC_TAKEN` uses architectural standard event alias: This event counts any taken architecturally visible exceptions such as IRQ, FIQ, SError, and other synchronous exceptions. Exceptions are counted whether or not they are taken locally..
- `EXC_RETURN` uses architectural standard event alias: This event counts any architecturally executed exception return instructions. For example: AArch64: ERET..
- `EXC_UNDEF` uses architectural standard event alias: This event counts the number of synchronous exceptions which are taken locally that are due to attempting to execute an instruction that is UNDEFINED. Attempting to execute instruction bi....
- `EXC_SVC` uses architectural standard event alias: This event counts SVC exceptions taken locally..
- `EXC_PABORT` uses architectural standard event alias: This event counts synchronous exceptions that are taken locally and caused by Instruction Aborts..
- `EXC_DABORT` uses architectural standard event alias: This event counts exceptions that are taken locally and are caused by data aborts or SErrors. Conditions that could cause those exceptions are attempting to read or write memory where the....

## Control Flow
At build time the perf PMU event tooling reads this JSON array as data, validates each object, and emits aliases or metrics into the generated event tables for the matching arm64 CPU model. Entries with `ArchStdEvent` forward a standard ARM event name into this model-specific catalog, sometimes adding a local description. At runtime perf exposes the resulting names as selectable events; the kernel PMU driver programs the encoded raw or architectural event selected by the user.

## Dependencies
The table depends on ARM architectural standard event names from the PMU event namespace. It is also tied to the CPU/model directory that selects this JSON during perf PMU event generation.

## Integration Points
This file integrates with the arm64 perf PMU event map for NVIDIA T410. Its event names become `perf list` aliases and `perf stat -e` selectors for the matching CPU or PMU. Descriptions are also surfaced to users through generated perf documentation and event listing output.

## Risks
A wrong event/config code or misspelled alias can silently steer users to the wrong hardware counter. Long public descriptions should remain consistent with short descriptions so generated documentation and `perf list` output do not diverge. Because these files are model-specific, copying entries across CPUs without checking implementation-defined semantics can produce plausible but incorrect measurements.

## Test and Build Signals
Signals include JSON parsing succeeds for the file; the perf PMU event generation step accepts the schema; `perf list` shows the expected names on matching hardware; `perf stat -e <name>` can program supported counters without alias lookup errors.
