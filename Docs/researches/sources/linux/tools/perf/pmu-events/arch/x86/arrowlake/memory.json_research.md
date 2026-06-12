# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/memory.json

## Purpose

`memory.json` defines Arrow Lake PMU events for memory-ordering stalls, memory transaction retirement, misaligned references, offcore reads, and load-head blocking. It complements `cache.json`: this file focuses more on load-buffer head stalls, memory ordering machine clears, misalignment, and transaction-level memory events.

The file is a JSON array of 45 event descriptors.

## Important APIs and Data Structures

Each object is a perf PMU event descriptor with fields such as:

- `EventName`: public name, including `LD_HEAD.*`, `MACHINE_CLEARS.MEMORY_ORDERING*`, `MEM_TRANS_RETIRED.*`, `MISALIGN_MEM_REF.*`, `OCR.DEMAND_DATA_RD.*`, and `OFFCORE_REQUESTS*`.
- `EventCode` and `UMask`: raw event selector values.
- `Unit`: PMU unit, with entries for `cpu_core`, `cpu_atom`, and `cpu_lowpower`.
- `Counter`: valid counter list.
- `MSRIndex` and `MSRValue`: present on 13 offcore-response entries.
- `Data_LA`: present on 11 precise memory-retirement entries.
- `CounterMask`: present on 1 outstanding-request cycle event.
- `BriefDescription`, optional `PublicDescription`, and `SampleAfterValue`: user-facing documentation and sampling hints.

The largest family is `LD_HEAD`, with 20 entries. These atom/low-power events classify cycles where the oldest load in the load buffer is stalled because of L1 miss, write-combining/request-buffer full, page walk, store-address conflict, store-data forwarding block, or other conditions, often with `_AT_RET` variants.

## Control Flow

The file has no executable control flow. The perf data path is:

1. Parse the JSON during pmu-events generation.
2. Store unit-scoped descriptors for Arrow Lake memory events.
3. Resolve requested events or metric references to a descriptor for the active PMU.
4. Program event selectors, optional offcore MSR filters, load-address sampling metadata, and counter masks.
5. Collect counts for memory stalls, memory ordering clears, transaction retirement, misalignment, and offcore traffic.

The semantic flow separates stall-cause attribution (`LD_HEAD.*`) from retired transaction categories (`MEM_TRANS_RETIRED.*`) and offcore response/request categories (`OCR.*`, `OFFCORE_REQUESTS*`).

## Dependencies

This table depends on perf's PMU JSON schema, x86 hybrid PMU support, and offcore-response MSR programming support. It also depends on precise load-address sampling support for the `Data_LA` events.

Metrics for memory latency, memory ordering, load/store stalls, and machine clears can reference these names. The `LD_HEAD` events are especially relevant to atom and low-power memory-bound analysis, while `MEM_TRANS_RETIRED` and `MISALIGN_MEM_REF` events feed broader memory behavior analysis.

## Integration Points

The file integrates with perf event selection and with derived memory/top-down metrics under the Arrow Lake architecture directory. It shares conceptual territory with `cache.json`, so metrics may use both files to distinguish cache hierarchy misses from memory-ordering and load-buffer stall causes.

Offcore entries integrate through `MSRIndex`/`MSRValue` fields. Precise retired-memory entries integrate through `Data_LA`, allowing address-aware analysis when hardware and perf mode support it.

## Risks

The boundary between `cache.json` and `memory.json` is easy to misunderstand. Both contain memory-related events, but this file's load-head and machine-clear events are not interchangeable with cache-miss events.

The `_AT_RET` variants have narrower semantics than similarly named non-retirement variants. Metrics or users that drop the suffix can change from "oldest load stalled" to "oldest load stalled and retirement also stalled."

Offcore filter encodings and `Data_LA` metadata are high risk because they can parse successfully while measuring a different response class or losing precise-address behavior.

Hybrid unit duplication must be preserved. Several `MACHINE_CLEARS.MEMORY_ORDERING` entries share the same public name but have different unit-specific descriptions and counter availability.

## Test and Build Signals

Useful signals include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/memory.json` reports 45 entries.
- The table has 35 unique event names and covers `cpu_core`, `cpu_atom`, and `cpu_lowpower`.
- Special fields include 13 `MSRIndex` entries, 11 `Data_LA` entries, and 1 `CounterMask` entry.
- No entry is marked deprecated.
- Perf generation should accept unit-specific duplicate names and optional offcore/load-address metadata.
- Runtime smoke checks on matching hardware would resolve representative events such as `LD_HEAD.L1_MISS_AT_RET`, `MACHINE_CLEARS.MEMORY_ORDERING`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_128`, and `MISALIGN_MEM_REF.LOADS`.
