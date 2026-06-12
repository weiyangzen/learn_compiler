# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/memory.json

## Purpose

`memory.json` is the Broadwell core PMU event table for memory-related events in Linux `perf`. It defines 240 event aliases covering TSX/HLE transactional memory, misaligned accesses, memory-ordering machine clears, sampled load latency, and a large matrix of offcore response filters.

The dominant role of the file is to expose Broadwell's `OFFCORE_RESPONSE` encodings as named perf events. Those entries let users select demand data reads, code reads, RFOs, prefetches, LLC hit/miss outcomes, local DRAM outcomes, and snoop response classes without manually programming the offcore response MSRs.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, and optional `PublicDescription` and `SampleAfterValue`.

Important field patterns:

- `OFFCORE_RESPONSE.*` entries use `EventCode` `0xB7, 0xBB`, `UMask` `0x1`, `MSRIndex` `0x1a6,0x1a7`, and event-specific `MSRValue` filters. There are 201 such entries.
- `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` entries use `EventCode` `0xcd`, `MSRIndex` `0x3F6`, threshold-specific `MSRValue` values, `Counter` `3`, `PEBS` `2`, `Data_LA` `1`, and errata `BDM100, BDM35`.
- `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.*`, and `TX_MEM.*` entries describe transactional memory starts, commits, abort classes, and abort causes.
- `MISALIGN_MEM_REF.LOADS` and `MISALIGN_MEM_REF.STORES` identify cache-line split load/store uops.
- `MACHINE_CLEARS.MEMORY_ORDERING` counts machine clears caused by memory-order conflicts.

The file has 37 entries with `PublicDescription`, 10 entries marked `PEBS`, 8 entries with `Data_LA`, 8 entries with errata annotations, and 209 entries with `MSRIndex`/`MSRValue` programming metadata.

## Control Flow

There is no executable control flow. Perf's pmu-events generation path parses this data and turns each object into an event alias for the Broadwell PMU.

At runtime, a selected event flows through perf as follows:

1. Perf resolves the user-facing `EventName`.
2. The core selector is built from `EventCode`, `UMask`, and counter constraints.
3. For load-latency and offcore-response events, perf also programs the listed `MSRIndex` with the event's `MSRValue`.
4. PEBS/Data Linear Address metadata controls whether precise sampling and data-address attribution are available for the relevant load-latency events.
5. Counts or samples are reported under the alias name and may be consumed directly or through higher-level perf metrics.

## Dependencies

The file depends on Linux perf's PMU event JSON schema and on Broadwell hardware support for the listed core events, PEBS load-latency sampling, and offcore response MSR filters.

The most important hardware dependencies are:

- general-purpose core counters `0,1,2,3`, with some events restricted to counter `3`;
- offcore response MSRs `0x1a6` and `0x1a7`;
- load-latency threshold MSR `0x3F6`;
- PEBS support for selected HLE/RTM and load-latency events;
- Broadwell-specific errata behavior for `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`.

## Integration Points

This file integrates with the rest of `tools/perf/pmu-events/arch/x86/broadwell` as the memory-domain event catalog. Metrics in neighboring Broadwell metric files can reference these aliases for memory latency, bandwidth, local DRAM, snoop, RFO, and transactional-memory analysis.

The offcore entries are especially important integration points because they bridge a simple perf alias to a multi-field hardware filter. `EventName` stability matters for scripts and metric expressions, while `MSRValue` stability matters for correctness of the actual hardware programming.

## Risks

The largest correctness risk is an incorrect `MSRValue` in an `OFFCORE_RESPONSE` alias. The JSON may still parse and perf may still count, but the selected request type, cache outcome, DRAM locality, or snoop class would be wrong.

Counter and precision metadata are also high risk. The load-latency entries are constrained to counter `3` and rely on PEBS/Data_LA support; relaxing or mislabeling those fields could cause scheduling failures or misleading sampled addresses.

Errata-marked `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` events need caution in user-facing analysis because Broadwell errata may affect count interpretation. Transactional memory events also depend on TSX/HLE availability, which may vary with firmware, kernel policy, or CPU stepping.

## Test and Build Signals

Useful checks are schema and perf-generation oriented:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/broadwell/memory.json` reports 240 entries.
- Key coverage includes 209 `MSRIndex` entries, 10 `PEBS` entries, 8 `Data_LA` entries, and 8 `Errata` entries.
- A perf build should accept the JSON and generate Broadwell event tables without parse or duplicate-alias errors.
- Runtime smoke tests on Broadwell hardware would include `perf list` showing aliases such as `OFFCORE_RESPONSE.ALL_DATA_RD...`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_128`, `HLE_RETIRED.START`, and `TX_MEM.ABORT_CONFLICT`.
