# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/memory.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f2cf079d233e_0001: lines 1-6434
- chunk_8e12a9487a0f_0002: lines 6435-7766

## Synthesized Findings

### chunk_f2cf079d233e_0001 lines 1-6434

# Chunk Research: chunk_f2cf079d233e_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/memory.json`  
Line range: 1-6434

## Scope

This chunk is the first 6,434 lines of a 7,766-line JSON PMU event table for the Linux perf `pmu-events` database, specifically the `arch/x86/cascadelakex` memory event set. It starts at the opening JSON array and contains complete event objects through `OFFCORE_RESPONSE.PF_L1D_AND_SW.L3_MISS_REMOTE_HOP1_DRAM.HITM_OTHER_CORE`, then stops at line 6434 inside the next event object's `BriefDescription`. The file-level JSON document is therefore not syntactically complete within this chunk.

The visible data is a list of event descriptor objects consumed by perf's PMU event tooling rather than executable code. The effective API is the schema and naming contract expected by the perf JSON parsers.

## Visible APIs and Data Contract

Each event object describes one named hardware performance event. Common schema keys visible in this chunk are:

- `EventName`: public perf event name, using dotted taxonomy such as `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_64`, `OCR.ALL_DATA_RD.L3_MISS.ANY_SNOOP`, or deprecated `OFFCORE_RESPONSE.*` aliases.
- `EventCode` and `UMask`: raw hardware event select and unit-mask values. Most offcore events use `EventCode: "0xB7, 0xBB"` and `UMask: "0x1"`.
- `Counter`: allowed programmable counters, generally `"0,1,2,3"`.
- `SampleAfterValue`: default sample period value, often `100003` for offcore events, with larger or smaller values for high-level latency and transaction events.
- `BriefDescription` and sometimes `PublicDescription`: human-readable perf descriptions.
- `MSRIndex` and `MSRValue`: extra model-specific register programming for events requiring MSR configuration. Offcore events use `MSRIndex: "0x1a6,0x1a7"`; load-latency events use `MSRIndex: "0x3F6"`.
- `PEBS`: visible on HLE and load-latency events, marking precise event support.
- `Data_LA`: visible on `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, indicating data linear-address sampling support.
- `CounterMask`: visible on `CYCLE_ACTIVITY.*` and `OFFCORE_REQUESTS_OUTSTANDING.*`.
- `Errata`: visible on `MACHINE_CLEARS.MEMORY_ORDERING` as `SKL089`.
- `Deprecated`: visible on legacy `OFFCORE_RESPONSE.*` entries, pointing users toward `OCR.*` replacements.

Visible event-family counts by `EventName` prefix are: 2 `CYCLE_ACTIVITY`, 8 `HLE_RETIRED`, 1 `MACHINE_CLEARS`, 8 `MEM_TRANS_RETIRED`, 350 `OCR`, 1 `OFFCORE_REQUESTS`, 3 `OFFCORE_REQUESTS_OUTSTANDING`, and 245 visible `OFFCORE_RESPONSE` names. The final chunk boundary also includes a partial `OFFCORE_RESPONSE.PF_L1D_AND_SW...HIT_OTHER_CORE_FWD` object whose `EventName` is beyond line 6434 and must be resolved by the next chunk.

## Event Families

The chunk opens with core memory-stall and transactional-memory events:

- `CYCLE_ACTIVITY.CYCLES_L3_MISS` and `CYCLE_ACTIVITY.STALLS_L3_MISS` use `EventCode: 0xA3`, different `CounterMask` values, and describe cycles or execution stalls while demand-load L3 misses are outstanding.
- `HLE_RETIRED.*` events use `EventCode: 0xC8` with different `UMask` values for HLE start, commit, and abort categories. `HLE_RETIRED.ABORTED` is marked PEBS-capable.
- `MACHINE_CLEARS.MEMORY_ORDERING` uses `EventCode: 0xC3`, carries erratum `SKL089`, and counts memory-ordering machine clears.
- `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` contains thresholds 4, 8, 16, 32, 64, 128, 256, and 512 cycles. These all use `EventCode: 0xcd`, `UMask: 0x1`, `PEBS: 2`, `Data_LA: 1`, and `MSRIndex: 0x3F6`, with `MSRValue` encoding the latency threshold.

Most of the chunk is generated-looking offcore response coverage. The modern `OCR.*` entries appear first. They combine request classes with L3-miss locality/snoop-result categories:

- Request classes visible in complete 25-entry blocks include `ALL_DATA_RD`, `ALL_PF_DATA_RD`, `ALL_PF_RFO`, `ALL_READS`, `ALL_RFO`, `DEMAND_CODE_RD`, `DEMAND_DATA_RD`, `DEMAND_RFO`, `OTHER`, `PF_L1D_AND_SW`, `PF_L2_DATA_RD`, `PF_L2_RFO`, `PF_L3_DATA_RD`, and `PF_L3_RFO`.
- Each complete request class expands across L3-miss response categories such as `ANY_SNOOP`, `HITM_OTHER_CORE`, `HIT_OTHER_CORE_FWD`, `HIT_OTHER_CORE_NO_FWD`, `NO_SNOOP_NEEDED`, `REMOTE_HITM`, `REMOTE_HIT_FORWARD`, `SNOOP_MISS`, `SNOOP_NONE`, local-DRAM variants, remote-DRAM `SNOOP_MISS_OR_NO_FWD`, and remote-hop1 DRAM variants.
- These entries program offcore response select registers through `MSRIndex: 0x1a6,0x1a7` and differ mainly by `MSRValue`.

After the `OCR.*` block, there are direct `OFFCORE_REQUESTS*` entries for demand-data read L3 misses and outstanding request cycles/counts. These use `EventCode: 0x60` or `0xB0` rather than the `0xB7, 0xBB` offcore-response pair.

The later visible section is a deprecated alias layer under `OFFCORE_RESPONSE.*`. These objects retain the same low-level `EventCode`, `MSRIndex`, `MSRValue`, `UMask`, counter list, and sample period shape as their corresponding `OCR.*` events, but carry `Deprecated: "1"` and descriptions of the form "Refer to new event OCR...". The deprecated block is visible from `OFFCORE_RESPONSE.ALL_DATA_RD...` through part of `OFFCORE_RESPONSE.PF_L1D_AND_SW...`; later deprecated request classes continue beyond the chunk.

## Control Flow and Consumer Behavior

There is no local code control flow. Runtime behavior comes from perf tooling that reads the JSON array, validates object keys, and exposes each `EventName` as a selectable event for the Cascadelake-X CPU model.

Expected consumer flow inferred from this data:

1. Load the full `memory.json` as one JSON array. This chunk alone cannot be parsed because it lacks the array tail and stops mid-object.
2. Iterate each object and register `EventName` as a perf event alias for the architecture.
3. Convert string-valued hardware encodings into PMU programming values: `EventCode`, `UMask`, optional `CounterMask`, optional `MSRIndex`/`MSRValue`, and optional PEBS/Data_LA metadata.
4. Preserve `Deprecated` metadata so user-facing tooling can warn or hide old `OFFCORE_RESPONSE.*` aliases while still accepting them.
5. Use `BriefDescription`/`PublicDescription` for perf list/help output.

The important control dependency is the full-file JSON structure: this chunk opens the array but cannot close it. Any parser, schema validator, or merge step must include the following chunks before attempting normal JSON parsing.

## State and Invariants

The file stores declarative hardware-event state. No mutable program state is modified here, but the entries encode PMU programming state used by perf:

- Counter availability is consistently limited to programmable counters `0,1,2,3` for visible events.
- Offcore-response events target MSRs `0x1a6,0x1a7`, so duplicate `EventCode: "0xB7, 0xBB"` events are distinguished by `MSRValue`.
- Load-latency sampling uses MSR `0x3F6`; changing these `MSRValue` thresholds would alter semantic meaning of `LOAD_LATENCY_GT_*`.
- Deprecated `OFFCORE_RESPONSE.*` aliases preserve backward compatibility with older event names while referring to `OCR.*`.
- Event-name taxonomy is part of the external interface; spelling, dots, and suffix ordering are significant for user commands and any generated indices.

## Dependencies

Visible dependencies are data-level rather than import-level:

- Linux perf's PMU events parser must understand this JSON schema and the special fields used here.
- The Cascadelake-X PMU hardware model must support these event codes, unit masks, PEBS capabilities, offcore response MSRs, and load-latency MSR settings.
- Deprecated entries depend on corresponding `OCR.*` replacement names being present in this file or adjacent chunks.
- The broader `pmu-events` build process likely combines this file with the architecture's other JSON event files and maps it to the correct CPU model.

## Risks

- The chunk boundary cuts an event object at line 6434. Any chunk-only validation with a JSON parser will fail unless it is boundary-aware.
- The file has many mechanically repeated offcore entries where a single typo in `MSRValue`, request-class suffix, or replacement name can create a valid-looking but wrong event.
- `OFFCORE_RESPONSE.*` aliases are deprecated but still present; consumers that drop deprecated entries could break backward compatibility for existing user scripts.
- Several `BriefDescription` strings in the `OCR.*` block are sparse or repeat the event name rather than describing behavior. User-facing help quality depends on later curation or upstream correctness.
- `EventCode: "0xB7, 0xBB"` and `MSRIndex: "0x1a6,0x1a7"` contain comma-separated alternatives in one string. Parsers must treat them as paired programming options, not a single scalar.
- Erratum `SKL089` on `MACHINE_CLEARS.MEMORY_ORDERING` indicates silicon-specific caveats that downstream documentation or tests should preserve.

## Unresolved Cross-Chunk References

- Lines 6433-6434 begin a deprecated `OFFCORE_RESPONSE.PF_L1D_AND_SW.L3_MISS_REMOTE_HOP1_DRAM.HIT_OTHER_CORE_FWD` object; its remaining fields continue after this chunk.
- The deprecated `OFFCORE_RESPONSE.PF_L1D_AND_SW` block is incomplete in this range, and later `OFFCORE_RESPONSE.PF_L2_*` and `PF_L3_*` deprecated aliases are visible only in later lines.
- The closing JSON array and any trailing complete event objects are outside this chunk, so whole-file validity and total event counts require the remaining chunks.
- Replacement target consistency for all deprecated entries can only be fully verified after later chunks confirm all referenced `OCR.*` names and any remaining aliases.


### chunk_8e12a9487a0f_0002 lines 6435-7766

# Chunk Research: chunk_8e12a9487a0f_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/memory.json`
Line range: 6435-7766

## Scope

This chunk covers the final section of the Cascade Lake Xeon `memory.json` perf PMU event table. It begins in the middle of one JSON object for a deprecated `OFFCORE_RESPONSE.PF_L1D_AND_SW.L3_MISS_REMOTE_HOP1_DRAM.HIT_OTHER_CORE_FWD` event, continues through a large block of deprecated `OFFCORE_RESPONSE.*` aliases that point users to newer `OCR.*` event names, then closes the file with RTM/TSX transaction events.

The visible entries are data records, not executable source. Each object describes one perf event selectable by `EventName`, `EventCode`, `UMask`, and related metadata. The first visible object is incomplete within this chunk because its `BriefDescription` starts at line 6434, just before the requested range. The chunk ends at the closing bracket of the top-level JSON array.

## APIs And Event Records

The chunk contributes event definitions consumed by Linux perf's PMU event tooling. The effective API surface is the JSON schema used by perf, with fields such as:

- `EventName`: user-visible perf event alias.
- `EventCode` and `UMask`: architectural event select and unit-mask encoding.
- `Counter`: allowed generic counters, consistently `0,1,2,3` in this chunk.
- `MSRIndex` and `MSRValue`: offcore response filter MSR programming for `OFFCORE_RESPONSE.*` events.
- `SampleAfterValue`: default sampling period, usually `100003` for offcore aliases and `2000003` for RTM/TSX events.
- `BriefDescription` and sometimes `PublicDescription`: human-readable metadata surfaced by perf list/help output.
- `Deprecated`: marks the offcore aliases as deprecated and tells users to prefer the corresponding `OCR.*` event.
- `PEBS`: present on `RTM_RETIRED.ABORTED`, with value `2`.

The visible event groups are:

- Deprecated `OFFCORE_RESPONSE.PF_L1D_AND_SW.*` tail entries for remote hop-1 DRAM snoop outcomes.
- Deprecated `OFFCORE_RESPONSE.PF_L2_DATA_RD.*`, `OFFCORE_RESPONSE.PF_L2_RFO.*`, `OFFCORE_RESPONSE.PF_L3_DATA_RD.*`, and `OFFCORE_RESPONSE.PF_L3_RFO.*` groups, split by `L3_MISS`, `L3_MISS_LOCAL_DRAM`, `L3_MISS_REMOTE_DRAM`, and `L3_MISS_REMOTE_HOP1_DRAM` response scopes.
- `RTM_RETIRED.*` events for transaction start, commit, and abort categories.
- `TX_EXEC.MISC*` events for instructions or nesting patterns that may cause transactional aborts.
- `TX_MEM.*` events for transactional memory abort causes and HLE elision-buffer conditions.

## Control Flow And Data Pattern

There is no local runtime control flow. Perf's build-time and runtime event infrastructure will parse the top-level JSON array and map each object into generated or loaded PMU event aliases.

The data flow for the deprecated offcore aliases is repetitive and bitmask-oriented. Each alias uses `EventCode` `0xB7, 0xBB`, `UMask` `0x1`, counters `0,1,2,3`, an offcore `MSRIndex` pair of `0x1a6,0x1a7`, and a unique `MSRValue` selecting request type plus response class. The request side varies across L1D/software prefetch, L2 data read prefetch, L2 RFO prefetch, L3 data read prefetch, and L3 RFO prefetch. The response side varies across snoop outcomes such as `ANY_SNOOP`, `HITM_OTHER_CORE`, `HIT_OTHER_CORE_FWD`, `HIT_OTHER_CORE_NO_FWD`, `NO_SNOOP_NEEDED`, `REMOTE_HITM`, `REMOTE_HIT_FORWARD`, `SNOOP_MISS`, `SNOOP_MISS_OR_NO_FWD`, and `SNOOP_NONE`.

The transaction events use simpler architectural encodings:

- `RTM_RETIRED.*` uses `EventCode` `0xC9` with `UMask` values from `0x1` through category masks such as `0x80`.
- `TX_EXEC.MISC*` uses `EventCode` `0x5d` with bitmask `UMask` values `0x1`, `0x2`, `0x4`, `0x8`, and `0x10`.
- `TX_MEM.*` uses `EventCode` `0x54` with bitmask `UMask` values for conflict, capacity, HLE buffer mismatch/not-empty/unsupported-alignment/store-to-lock, and buffer-full conditions.

## State And Invariants

The main state encoded by this chunk is the mapping between perf alias names and hardware programming values. Important invariants visible here include:

- All visible `OFFCORE_RESPONSE.*` entries are marked deprecated and reference a replacement `OCR.*` name in `BriefDescription`.
- All visible `OFFCORE_RESPONSE.*` entries depend on offcore response MSRs `0x1a6` and `0x1a7`; the same event can be programmed through either event code `0xB7` or `0xBB`.
- Offcore aliases use a default `SampleAfterValue` of `100003`; transaction events use `2000003`.
- Counter eligibility is consistently limited to counters `0,1,2,3`.
- The chunk closes the JSON array, so the previous chunks must leave a syntactically valid sequence of comma-separated objects and this chunk must not add a trailing comma after the final object.
- The line range starts after the opening of the first object, so line-local analysis must treat the first visible entry as a continuation from line 6434.

## Dependencies

These records depend on the perf PMU event JSON schema and the Linux tools that parse this file under `tools/perf/pmu-events`. Downstream consumers include perf event alias generation, `perf list`, and runtime event lookup for Cascade Lake Xeon x86 PMUs.

The deprecated offcore records depend on hardware support for offcore response MSR filtering. Their correctness is tied to Intel Cascade Lake Xeon event encodings, including the meanings of event codes `0xB7`/`0xBB`, unit mask `0x1`, MSR indices `0x1a6`/`0x1a7`, and each `MSRValue` bit composition. The replacement `OCR.*` aliases referenced in descriptions are not defined in this visible chunk, so consumers need other portions of the event data to resolve the preferred names.

The RTM and TSX events depend on Intel TSX/HLE/RTM architectural behavior and on kernel/perf support for exposing these events. Some systems may have TSX disabled or constrained by microcode, kernel policy, or CPU errata; the JSON records themselves do not express those availability constraints.

## Risks

The largest maintenance risk is alias drift between deprecated `OFFCORE_RESPONSE.*` names and their referenced `OCR.*` replacements. If an `MSRValue` differs from the replacement event, or if the replacement name is renamed elsewhere, perf users may receive misleading migration guidance while the old alias still programs hardware.

Offcore response filters are dense bitmasks. A one-digit error in `MSRValue` can silently select a different request type, locality bucket, or snoop response. Because the entries are highly repetitive, copy/paste mistakes are plausible and hard to detect by visual inspection.

The first object is split across the chunk boundary. A per-chunk report or mechanical processor that assumes line 6435 starts a complete object would miss the `BriefDescription` from line 6434 and could misclassify the entry.

The final closing bracket is part of this chunk. Any future edit that appends events after `TX_MEM.HLE_ELISION_BUFFER_FULL` must restore comma placement and keep the top-level JSON valid.

RTM/HLE event descriptions are terse and rely on TSX terminology. They may be technically correct but are vulnerable to interpretation issues when TSX is disabled or when users expect abort categories to be mutually exclusive; `RTM_RETIRED.ABORTED` explicitly notes that multiple categories may count as one.

## Unresolved Cross-Chunk References

- The opening fields of the first visible event, including its `BriefDescription`, begin at line 6434 in the preceding chunk.
- The replacement `OCR.*` events referenced by every deprecated `OFFCORE_RESPONSE.*` description are not visible here and must be checked elsewhere in this file or related Cascade Lake event files.
- Earlier chunks define the beginning of the top-level JSON array and preceding memory/offcore event families, which are needed to understand full ordering and duplicate-name constraints.
- The perf parser, generated PMU event tables, and schema validation logic live outside this JSON data file.
- Hardware documentation for Cascade Lake offcore response filters and TSX event semantics is external to this repository chunk and is required to independently validate `MSRValue` bit meanings.

