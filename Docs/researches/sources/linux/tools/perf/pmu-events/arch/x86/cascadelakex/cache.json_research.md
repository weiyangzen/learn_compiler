# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c5af825a8fd1_0001: lines 1-6676
- chunk_2667c182854e_0002: lines 6677-13385
- chunk_9362518bdb22_0003: lines 13386-13416

## Synthesized Findings

### chunk_c5af825a8fd1_0001 lines 1-6676

# Chunk Research: chunk_c5af825a8fd1_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json`
Line range: 1-6676

## Scope

This chunk is the first half of the Cascade Lake X x86 cache PMU event JSON file consumed by perf's `pmu-events` generation pipeline. It starts at the opening JSON array and includes complete event objects through `OFFCORE_RESPONSE.ALL_PF_DATA_RD.L3_HIT.ANY_SNOOP`, then ends inside the next deprecated offcore-response event object.

The full file has 1,280 event objects and 13,416 lines. Within this line range, 665 complete event records are visible before the split object, covering core snoop responses, IDI writeback policy events, L1/L2/L3 cache events, retired memory events, most of the modern `OCR.*` offcore-response aliases in the first half of the file, and the beginning of deprecated `OFFCORE_RESPONSE.*` aliases.

## APIs And Data Defined

The API surface is declarative data rather than C functions. Each JSON object defines a named perf PMU event alias that `tools/perf/pmu-events/jevents.py` lowers into generated C tables for lookup by event name.

The visible complete records use these JSON keys:

- `EventName`: public event alias, later lowercased by `jevents.py` for matching.
- `EventCode` and `UMask`: raw architectural/config event selector fields. Most ordinary core events use a single event code; offcore-response records use `EventCode` `0xB7, 0xBB` with `UMask` `0x1`.
- `Counter`: allowed programmable counters, consistently `0,1,2,3` in this chunk.
- `SampleAfterValue`: default sampling period.
- `BriefDescription` and, for 63 complete records, `PublicDescription`: short and long descriptions shown in perf event listings/help.
- Optional control metadata: `CounterMask`, `AnyThread`, `Errata`, `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, and `Deprecated`.

The complete events in this range group as follows:

- `CORE_SNOOP_RESPONSE.*`: seven snoop response encodings on event `0xEF`.
- `IDI_MISC.*`: writeback downgrade/upgrade hints on event `0xFE`.
- `L1D.*` and `L1D_PEND_MISS.*`: L1 data replacement and pending-miss/fill-buffer pressure events on event `0x51` and `0x48`.
- `L2_LINES_IN.*`, `L2_LINES_OUT.*`, `L2_RQSTS.*`, and `L2_TRANS.*`: L2 line movement, requests, hits, misses, RFO/code/prefetch traffic, and writebacks.
- `LONGEST_LAT_CACHE.*`: L3 reference/miss events with `Errata` `SKL057`.
- `MEM_INST_RETIRED.*`, `MEM_LOAD_RETIRED.*`, `MEM_LOAD_L3_HIT_RETIRED.*`, `MEM_LOAD_L3_MISS_RETIRED.*`, and `MEM_LOAD_MISC_RETIRED.*`: retired memory instruction/source events, many marked `PEBS` and `Data_LA`.
- `OCR.*`: 537 complete modern offcore-response aliases using `MSRIndex` `0x1a6,0x1a7` and per-event `MSRValue` filters.
- `OFFCORE_REQUESTS*`: request and outstanding-request counter events.
- `OFFCORE_RESPONSE.*`: 49 complete deprecated aliases in this chunk, pointing users to corresponding `OCR.*` names.

Notable counts among the complete records in this chunk: 586 records require `MSRIndex`/`MSRValue`, 50 complete records are marked `Deprecated`, 25 complete records are marked `PEBS`, 26 include `Data_LA`, two include `Errata`, seven include `CounterMask`, and one uses `AnyThread`.

## Control Flow

There is no runtime control flow in this JSON file. The control flow is in the build and lookup pipeline that consumes it:

1. The perf build runs `tools/perf/pmu-events/jevents.py` over model-specific JSON files under `tools/perf/pmu-events/arch`.
2. `jevents.py` reads each object, parses fields such as `EventCode`, `EventName`, descriptions, `PEBS`, `MSRIndex`, `MSRValue`, and deprecation metadata, and emits compressed generated C data in `pmu-events.c`.
3. Generated helpers such as `pmu_events_table__for_each_event` and `pmu_events_table__find_event` decompress records and find aliases by name for the matching CPU/PMU table.
4. Perf parse/list code can then expose these aliases to commands such as `perf list` and translate selected aliases into PMU config terms.

For offcore-response events, the data-driven path also carries `MSRIndex` and `MSRValue`: the event alias is not just the event select/umask pair but also a filter value for offcore response MSRs `0x1a6`/`0x1a7`. The split between `OCR.*` and deprecated `OFFCORE_RESPONSE.*` names is handled by separate alias records with different names and deprecation metadata, not by conditional logic in this file.

## State And Data Effects

This chunk has no mutable state and performs no direct hardware access. Its data affects generated perf state:

- Event names become discoverable alias strings in generated PMU event tables.
- `EventCode`, `UMask`, `Counter`, `CounterMask`, and `AnyThread` constrain the PMU config perf builds for selected events.
- `MSRIndex`/`MSRValue` fields define offcore-response filter programming requirements for the `OCR.*` and deprecated `OFFCORE_RESPONSE.*` aliases.
- `PEBS` and `Data_LA` mark events that support precise sampling and load address capture in perf metadata.
- `Deprecated` changes how aliases should be presented to users and points old `OFFCORE_RESPONSE.*` names toward `OCR.*` replacements.
- `Errata` contributes spec-update text to generated event descriptions.

Incorrect data here would not change perf control flow directly, but it can cause perf to program incorrect counters/MSRs, hide or mislabel valid aliases, advertise unsupported precise sampling, or direct users toward stale/deprecated event names.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` is the main generator that parses these JSON fields and emits generated event tables.
- `sources/linux/tools/perf/pmu-events/Build`, `Makefile.perf`, and `Makefile.config` wire JSON event generation into the perf build unless `NO_JEVENTS=1` is used.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps x86 CPU IDs/models to model directories such as `cascadelakex`; this chunk alone does not decide when the table is selected.
- Generated `pmu-events.c` and public `pmu-events.h` provide runtime table accessors such as `pmu_events_table__find_event` and `perf_pmu__find_events_table`.
- Perf parser/listing tests under `sources/linux/tools/perf/tests` exercise PMU event alias parsing and lookup behavior.
- The semantics of individual Intel event codes, PEBS eligibility, offcore-response MSR bit fields, and erratum `SKL057` depend on Intel CPU performance-monitoring documentation outside this chunk.

## Risks And Invariants

- The JSON structure must remain a valid array of objects. This line range ends mid-object, so chunk-local parsing of only lines 1-6676 is intentionally invalid JSON unless the next chunk is included.
- Event aliases are string APIs. Renaming `OCR.*`, `OFFCORE_RESPONSE.*`, `MEM_LOAD_RETIRED.*`, or other names can break user scripts and perf tests even when the numeric encoding is unchanged.
- `EventCode` values containing comma-separated alternatives, especially `0xB7, 0xBB`, must be preserved. `jevents.py` parses the first code for `eventcode`, while the alias still carries offcore MSR metadata; changing the string shape can alter generation.
- The `MSRIndex`/`MSRValue` pairs are critical for offcore-response aliases. Most visible aliases share `MSRIndex` `0x1a6,0x1a7` and `UMask` `0x1`, so the main differentiator is the per-event `MSRValue`.
- Deprecated aliases should remain paired with their replacement `OCR.*` aliases until intentionally removed; otherwise older user-facing event names lose migration guidance.
- `PEBS` and `Data_LA` flags are observable capabilities. False positives can lead perf users to request unsupported precise/address sampling; false negatives hide useful sampling support.
- Repetitive generated descriptions in many `OCR.*` records are not just prose noise: `BriefDescription` still becomes user-visible generated data.
- `LONGEST_LAT_CACHE.*` carries `Errata` `SKL057`; dropping it would remove spec-update context from generated descriptions.
- Counter constraints are consistently `0,1,2,3` in complete records here. Any exception should be reviewed as intentional hardware-specific behavior.

## Unresolved Cross-Chunk References

- Lines 6668-6676 start `OFFCORE_RESPONSE.ALL_PF_DATA_RD.L3_HIT.HITM_OTHER_CORE` but omit its closing fields and object terminator. The rest of that event begins in the next chunk.
- The remaining deprecated `OFFCORE_RESPONSE.ALL_PF_DATA_RD.*` aliases, later offcore-response groups, and the closing JSON array are after this chunk.
- Complete-file validation, duplicate detection, and stable sort expectations require the second half of `cache.json`.
- CPU model selection for this file depends on x86 mapfile entries outside this source chunk.
- The precise interpretation of offcore `MSRValue` filter bits cannot be reconstructed from this JSON alone; it requires Intel offcore-response MSR documentation or the upstream generation source.


### chunk_2667c182854e_0002 lines 6677-13385

# Chunk Research: chunk_2667c182854e_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json`
Line range: 6677-13385

## Scope

This chunk is a middle slice of the Cascade Lake X cache PMU event JSON table used by Linux perf's PMU events pipeline. It contains mostly generated/static event metadata rather than executable code. The visible complete records are 608 deprecated `OFFCORE_RESPONSE.*` aliases, followed by `SQ_MISC.SPLIT_LOCK` and `SW_PREFETCH_ACCESS.ANY`. The range also includes two chunk-boundary fragments: line 6677 is the final `UMask` field and close of an `OFFCORE_RESPONSE.ALL_PF_DATA_RD.L3_HIT.HITM_OTHER_CORE` object that began before the chunk, while lines 13384-13385 begin the next `SW_PREFETCH_ACCESS.NTA` object.

The dominant purpose of this slice is compatibility: old `OFFCORE_RESPONSE` event names are retained with `Deprecated: "1"` and `BriefDescription` strings pointing users to equivalent `OCR.*` names.

## APIs And Data Contract

The "API" here is the perf PMU event JSON schema consumed by tooling under `tools/perf/pmu-events`, not C-callable functions. Each complete offcore alias record uses a repeated shape:

- `BriefDescription`: deprecation notice naming the replacement `OCR.*` event.
- `Counter`: fixed to `0,1,2,3`.
- `Deprecated`: fixed to `"1"`.
- `EventCode`: fixed to `"0xB7, 0xBB"`, allowing either offcore response selector.
- `EventName`: legacy `OFFCORE_RESPONSE.<request>.<supplier-or-hit-state>.<snoop-state>` name.
- `MSRIndex`: fixed to `"0x1a6,0x1a7"` for offcore response MSR programming.
- `MSRValue`: request/result/snoop mask value for the selected legacy event.
- `SampleAfterValue`: fixed to `"100003"` for the offcore records.
- `UMask`: fixed to `"0x1"`.

The two non-deprecated complete records at the end use simpler architectural event encodings:

- `SQ_MISC.SPLIT_LOCK` uses event code `0xF4`, umask `0x10`, counters `0,1,2,3`, sample period `100003`, and a public description for cache-line split locks sent to uncore.
- `SW_PREFETCH_ACCESS.ANY` uses event code `0x32`, umask `0xf`, counters `0,1,2,3`, sample period `2000003`, and counts executed software prefetch instructions across PREFETCHNTA, PREFETCHW, PREFETCHT0, PREFETCHT1, and PREFETCHT2.

## Event Families

Visible complete `OFFCORE_RESPONSE` aliases are organized as repeated request families:

- `ALL_PF_DATA_RD`: 44 complete aliases in this chunk, because the family begins in the previous chunk.
- `ALL_PF_RFO`: 47 aliases.
- `ALL_READS`: 47 aliases.
- `ALL_RFO`: 47 aliases.
- `DEMAND_CODE_RD`: 47 aliases.
- `DEMAND_DATA_RD`: 47 aliases.
- `DEMAND_RFO`: 47 aliases.
- `OTHER`: 47 aliases.
- `PF_L1D_AND_SW`: 47 aliases.
- `PF_L2_DATA_RD`: 47 aliases.
- `PF_L2_RFO`: 47 aliases.
- `PF_L3_DATA_RD`: 47 aliases.
- `PF_L3_RFO`: 47 aliases.

Within each full request family, the aliases enumerate a consistent matrix of response categories:

- `ANY_RESPONSE`.
- `L3_HIT` combined with snoop outcomes such as `ANY_SNOOP`, `HITM_OTHER_CORE`, `HIT_OTHER_CORE_FWD`, `HIT_OTHER_CORE_NO_FWD`, `NO_SNOOP_NEEDED`, `SNOOP_HIT_WITH_FWD`, `SNOOP_MISS`, and `SNOOP_NONE`.
- MESI-qualified L3 hits: `L3_HIT_E`, `L3_HIT_F`, `L3_HIT_M`, and `L3_HIT_S`, each with the visible snoop/result variants used in the file.
- Persistent-memory local hit variants under `PMM_HIT_LOCAL_PMM`.
- `SUPPLIER_NONE` variants.

## Control Flow

There is no local runtime control flow in this chunk. Perf's build-time/event-loading control flow is implied:

1. The JSON array is parsed as a sequence of PMU event descriptions.
2. Event records are converted into perf event tables or runtime PMU aliases.
3. For deprecated `OFFCORE_RESPONSE.*` entries, consumers can still resolve legacy names while user-facing metadata directs users to `OCR.*` replacements.
4. When a user selects one of these events, perf must program the selected event code/umask and, for offcore events, the corresponding `MSRIndex`/`MSRValue` pair.

The visible data relies on order and object completeness only at JSON-array level. Individual entries are independent; there are no local references between objects beyond the repeated naming and mask pattern.

## State And Dependencies

The chunk mutates no runtime state by itself. Its state is declarative PMU metadata:

- Deprecated alias state is encoded with `Deprecated: "1"`.
- Offcore response filter state is encoded as `MSRValue`, with `MSRIndex` selecting the offcore response MSRs `0x1a6` and `0x1a7`.
- Counter eligibility is limited to programmable counters `0,1,2,3`.
- Default sampling periods differ by family: `100003` for offcore and split-lock records, `2000003` for software prefetch access.

Dependencies visible from the data include:

- The perf PMU event JSON parser and generated table tooling must understand fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `Deprecated`, `MSRIndex`, `MSRValue`, `BriefDescription`, and `PublicDescription`.
- Hardware support is Cascade Lake X-specific and depends on Intel offcore response MSR semantics for `0x1a6`/`0x1a7`.
- Replacement event names in `BriefDescription` depend on corresponding `OCR.*` entries elsewhere in this same JSON file or neighboring chunks.
- Consumers must preserve comma-separated alternatives in `EventCode` and `MSRIndex`, not treat them as scalar integers.

## Risks And Invariants

- The range is not self-contained JSON. A chunk-level reader must merge with adjacent chunks before validating the full array.
- The `ALL_PF_DATA_RD` family is incomplete inside this range; at least the preceding `ANY_RESPONSE`, `L3_HIT.ANY_SNOOP`, and `L3_HIT.HITM_OTHER_CORE` context is outside or partly outside the chunk.
- The final `SW_PREFETCH_ACCESS.NTA` object is only started in this range. Its encoding and relation to `SW_PREFETCH_ACCESS.ANY` must be completed from the next lines.
- Deprecated aliases must continue to map to the exact legacy `MSRValue` masks. Any mechanical rename to `OCR.*` without preserving masks would risk breaking scripts that still request `OFFCORE_RESPONSE.*` names.
- `SNOOP_NOT_NEEDED` appears in PMM-local names while many other families use `NO_SNOOP_NEEDED`; consumers should treat these as literal event-name components, not normalize them casually.
- The repeated `EventCode: "0xB7, 0xBB"` and `MSRIndex: "0x1a6,0x1a7"` pair is an important invariant for offcore response aliases. Schema code that assumes one event code or one MSR index per row would mishandle this data.
- `SQ_MISC.SPLIT_LOCK` includes `PublicDescription` while most records here only have `BriefDescription`; report generation and documentation tooling should tolerate optional description fields.

## Unresolved Cross-Chunk References

- The object ending at line 6678 begins before this range and should be interpreted with the previous chunk.
- The `SW_PREFETCH_ACCESS.NTA` object beginning at lines 13384-13385 continues after this range.
- The replacement `OCR.*` targets named in every deprecated `BriefDescription` are not defined in this slice and must be resolved elsewhere in `cache.json`.
- The complete JSON array open, final close, and surrounding event families are outside this chunk.
- The perf parser/generator code that consumes these records is outside this source file, so exact validation, generated C output, and UI behavior require cross-file research under `tools/perf/pmu-events`.


### chunk_9362518bdb22_0003 lines 13386-13416

# Chunk Research: chunk_9362518bdb22_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/cache.json`
Line range: 13386-13416

## Scope

This chunk is the final slice of the CascadelakeX cache PMU event JSON table. It contains the end of the `SW_PREFETCH_ACCESS.NTA` event object, three complete `SW_PREFETCH_ACCESS.*` event objects, and the closing `]` for the top-level JSON array.

The range is data-only JSON consumed by perf's PMU event generation path. It contains no executable code, functions, classes, or local control structures. The events in this range describe retired software-prefetch instruction counts for x86 CascadelakeX cores.

## APIs And Data Defined

- The visible event namespace is `SW_PREFETCH_ACCESS`, with subevents for specific software prefetch instruction forms.
- Lines 13386-13391 complete `SW_PREFETCH_ACCESS.NTA`, using `Counter` `0,1,2,3`, `EventCode` `0x32`, `SampleAfterValue` `2000003`, and `UMask` `0x1`. The event's opening brace and `BriefDescription` are immediately before this range.
- Lines 13392-13399 define `SW_PREFETCH_ACCESS.PREFETCHW`, counting `PREFETCHW` instructions with `EventCode` `0x32`, `UMask` `0x8`, counters `0,1,2,3`, and default sample period `2000003`.
- Lines 13400-13407 define `SW_PREFETCH_ACCESS.T0`, counting `PREFETCHT0` instructions with `EventCode` `0x32`, `UMask` `0x2`, counters `0,1,2,3`, and default sample period `2000003`.
- Lines 13408-13415 define `SW_PREFETCH_ACCESS.T1_T2`, counting `PREFETCHT1` or `PREFETCHT2` instructions with `EventCode` `0x32`, `UMask` `0x4`, counters `0,1,2,3`, and default sample period `2000003`.
- Line 13416 closes the JSON array for the entire `cache.json` topic file.

These entries expose symbolic perf event aliases. During `jevents.py` processing, `EventName` is lower-cased for the generated perf alias name, `EventCode` becomes the base `event=` selector, `UMask` becomes `umask=`, and `SampleAfterValue` becomes `period=` in generated event strings.

## Control Flow

There is no direct runtime control flow inside this chunk. The relevant generation and runtime flow is external:

1. `tools/perf/pmu-events/jevents.py` loads this JSON file as part of the `arch/x86/cascadelakex` PMU event set.
2. Each JSON object is converted into generated `struct pmu_event` table data in `pmu-events.c`.
3. At perf runtime, CascadelakeX CPU matching selects the generated event table.
4. `pmu_add_cpu_aliases_table()` iterates the table and registers aliases so users can request names such as `sw_prefetch_access.t0` instead of manually specifying `event=0x32,umask=0x2,period=2000003`.

The four visible prefetch subevents are parallel encodings of the same hardware event select `0x32`; control differentiation is entirely through the unit-mask bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The generated data affects perf's alias database for CascadelakeX core PMUs.
- The hardware state observed by these events is the count of executed software prefetch instructions, split by instruction form.
- All visible entries are constrained to programmable core counters `0,1,2,3`.
- The default sampling period is consistently `2000003`, so generated aliases will bias sampling behavior the same way for each visible subevent unless a user overrides the period.
- `SW_PREFETCH_ACCESS.T1_T2` intentionally merges two instruction forms behind one umask value; perf users cannot separate T1 from T2 using this visible alias alone.

## Dependencies

- The file depends on the perf PMU events build path under `sources/linux/tools/perf/pmu-events`, especially `jevents.py`, which parses fields such as `EventName`, `BriefDescription`, `EventCode`, `UMask`, and `SampleAfterValue`.
- Runtime alias creation depends on generated `pmu-events.c` tables and the APIs declared in `sources/linux/tools/perf/pmu-events/pmu-events.h`.
- The aliases are consumed by perf PMU code in `sources/linux/tools/perf/util/pmu.c`, where generated events are added to PMU alias lists.
- CascadelakeX model selection depends on the surrounding x86 PMU events map files and directories outside this chunk.
- Semantic correctness depends on Intel CascadelakeX PMU event definitions for event select `0x32` and the visible umask assignments.

## Risks And Invariants

- The range begins in the middle of the `SW_PREFETCH_ACCESS.NTA` object. A chunk-local parser starting at line 13386 would not see valid standalone JSON.
- The file-level JSON array closes in this range. Removing or misplacing the final `]` would invalidate the complete `cache.json` file.
- All four visible subevents share `EventCode` `0x32`; their identity depends on distinct `UMask` values. Accidentally changing an umask would silently count a different prefetch instruction class while leaving the alias name plausible.
- `SW_PREFETCH_ACCESS.ANY` immediately before this range uses aggregate `UMask` `0xf`; the visible component masks `0x1`, `0x2`, `0x4`, and `0x8` should remain consistent with that aggregate.
- Event names are API-like user-facing aliases after lower-casing. Renaming suffixes such as `.PREFETCHW`, `.T0`, or `.T1_T2` can break scripts and documentation that refer to perf event names.
- The `Counter` field limits these aliases to counters `0,1,2,3`; widening or narrowing that field changes scheduling constraints for perf event groups.

## Unresolved Cross-Chunk References

- Lines 13384-13385 before this range contain the opening brace and `BriefDescription` for the `SW_PREFETCH_ACCESS.NTA` object whose remaining fields start at line 13386.
- The aggregate `SW_PREFETCH_ACCESS.ANY` event immediately before this range is needed to verify the full relationship between `UMask` `0xf` and the per-instruction masks visible here.
- The top-level opening `[` and all earlier cache PMU events are outside this chunk, so full JSON validity and event ordering must be checked at the complete-file level.
- CascadelakeX CPU-to-event-table mapping is external to this chunk, so this range alone cannot prove which CPUID strings expose these aliases.
- The authoritative hardware meaning of event `0x32` and each prefetch umask is external to the JSON file and must be verified against Intel PMU documentation or the source data used to generate this file.

