# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_36b4ae63d19e_0001: lines 1-5928
- chunk_7c9d9d8ff173_0002: lines 5929-12829
- chunk_9fc83f3776fc_0003: lines 12830-13057

## Synthesized Findings

### chunk_36b4ae63d19e_0001 lines 1-5928

# Chunk Research: chunk_36b4ae63d19e_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`  
Line range: 1-5928

## Scope

This chunk is the opening portion of the Cascade Lake Xeon uncore cache PMU event table used by Linux `perf`. The full source is a JSON array with 1,203 event descriptor objects; this chunk covers the array start and the first 551 visible `EventName` fields, but the requested line range ends inside the descriptor for `UNC_CHA_TxR_VERT_CYCLES_FULL.AD_AG0`.

The visible data is almost entirely `CHA` unit event metadata for the cache/home-agent mesh stop. It starts with derived high-level LLC miss/reference aliases, then lists many `UNC_CHA_*` raw uncore events covering CMS agent credits, core snoops, directory and LLC behavior, IODC, PMM memory-mode conflicts, request queues, ring ingress/egress, snoop responses, TOR inserts/occupancy, and horizontal/vertical transgress (`TxR`) queue conditions.

## APIs And Data Shape

There are no callable APIs or functions in this chunk. The effective API is declarative data consumed by perf's PMU event tooling:

- Each object describes one perf event exposed for the Cascade Lake Xeon model directory.
- Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, and `PerPkg`.
- `Unit` is consistently `CHA` in this range, making these events package-scoped CHA uncore events.
- `Counter` is normally `0,1,2,3`, indicating the usable counter set for the CHA PMU.
- `PerPkg` is `1`, so perf should aggregate/interpret these as package-level events rather than per-core CPU events.
- Many entries carry `Experimental: 1`, which is part of the event metadata surfaced by the generated perf tables.
- A few high-level aliases at the beginning include `Filter` values such as `config1=...`; the streaming-store aliases also include `ScaleUnit: 64Bytes`.

Prominent event families visible in this chunk include:

- `LLC_MISSES.*` and `LLC_REFERENCES.*` aliases derived from `UNC_CHA_TOR_INSERTS.IA_MISS`.
- `UNC_CHA_AG{0,1}_{AD,BL}_CRD_{ACQUIRED,OCCUPANCY}` transgress credit counters.
- `UNC_CHA_CORE_PMA`, `UNC_CHA_CORE_SNP`, `UNC_CHA_DIR_*`, `UNC_CHA_HITME_*`, `UNC_CHA_LLC_LOOKUP`, `UNC_CHA_LLC_VICTIMS`, `UNC_CHA_REQUESTS`, `UNC_CHA_SNOOPS_SENT`, and snoop-response families.
- `UNC_CHA_RxC_*` ingress/request-queue insert, reject, retry, and occupancy families.
- `UNC_CHA_RxR_*` ring receive/bypass/starvation/occupancy families.
- `UNC_CHA_TOR_INSERTS.*` and `UNC_CHA_TOR_OCCUPANCY.*` families for transaction-ordering-resource allocation and occupancy.
- `UNC_CHA_TxR_HORZ_*`, `UNC_CHA_TxR_VERT_ADS_USED.*`, and `UNC_CHA_TxR_VERT_BYPASS.*` transgress egress/ring families.

## Control Flow

This chunk has no executable control flow. Runtime behavior is data-driven:

1. During the perf build, `tools/perf/pmu-events/jevents.py` reads JSON event files under `tools/perf/pmu-events/arch/<arch>/<model>/`.
2. The x86 `mapfile.csv` maps Cascade Lake Xeon model identifiers to the `cascadelakex` event directory.
3. `jevents.py` converts this JSON metadata into generated C tables in `pmu-events.c`.
4. Perf's PMU/event lookup code uses those generated tables to map event names, event codes, unit masks, config filters, package scope, descriptions, and units into user-visible event aliases and encodings.

Within this chunk, ordering is simple array order. There is no branching or inheritance inside the JSON, but event families are represented as repeated objects that share an `EventCode` and differ by `EventName` suffix and `UMask`.

## State And Invariants

The source file itself is static metadata. Its important state is the integrity of each descriptor and the consistency of repeated families:

- `EventCode` plus `UMask` is the hardware selector pair for most raw events. For example, the first TOR alias group and the later `UNC_CHA_TOR_INSERTS.*` family share `EventCode: 0x35` with different masks and optional `Filter` constraints.
- `Filter` values encode extra `config1` qualifiers for derived LLC and streaming-store aliases. These are not free-text comments; they become perf event configuration fields.
- `Experimental: 1` appears on most low-level CHA rows in the chunk, but not all user-facing aliases. Tooling and generated output must preserve this flag.
- Repeated suffix sets encode hardware dimensions. Examples include `TGR0` through `TGR5`, virtual-network/reject reasons such as `AD_REQ_VN0`, `BL_WB_VN0`, `IV_NON_UPI`, and ring/agent dimensions such as `AD_AG0`, `AD_AG1`, `AK_AG0`, `BL_AG1`.
- Some aggregate masks intentionally combine lower-level states, such as `UNC_CHA_TOR_INSERTS.ALL` using `UMask: 0xff` and local/remote or hit/miss aggregate entries using mask combinations.
- Descriptions are part of the user-visible perf metadata. Spelling, punctuation, and duplicated phrases may look cosmetic but can affect generated table tests or documentation comparisons.

The chunk contains 550 complete event objects ending at `UNC_CHA_TxR_VERT_BYPASS.IV` on line 5918. It then starts one additional object for `UNC_CHA_TxR_VERT_CYCLES_FULL.AD_AG0`, but line 5928 stops before that object's closing brace and comma.

## Dependencies

Direct data consumers and surrounding files visible from this repository include:

- `sources/linux/tools/perf/pmu-events/jevents.py`, which parses PMU JSON and emits generated C event tables.
- `sources/linux/tools/perf/pmu-events/Build`, which wires `jevents.py` into the perf build and generated `pmu-events.c` flow.
- `sources/linux/tools/perf/pmu-events/README`, which documents the JSON plus mapfile model.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv`, which maps Cascade Lake Xeon CPU IDs to the `cascadelakex` model directory.
- Sibling Cascade Lake Xeon JSON files such as `cache.json`, `uncore-memory.json`, `uncore-interconnect.json`, `uncore-io.json`, `uncore-power.json`, `clx-metrics.json`, and `metricgroups.json`, which together form the model's event and metric set.
- Perf runtime code that consumes generated event tables, including `tools/perf/util/pmu.c` and headers under `tools/perf/pmu-events/`.

Schema expectations are implicit in perf's PMU event JSON parser rather than declared in this file. Field names such as `EventName`, `EventCode`, `UMask`, `Unit`, `BriefDescription`, `PublicDescription`, `Filter`, `ScaleUnit`, `Counter`, `PerPkg`, and `Experimental` must remain compatible with that parser.

## Risks And Maintenance Notes

The requested chunk is not standalone valid JSON because it ends inside an object. Whole-file parsing must use the full `uncore-cache.json`, not this line slice.

Manual edits are high-risk because most rows are hardware encodings. Changing an `EventCode`, `UMask`, `Filter`, or suffix can silently point a perf alias at a different uncore signal.

Many families are repetitive and easy to damage with copy/paste edits. The repeated dimensions (`AG0/AG1`, `AD/AK/BL/IV`, `TGR0..TGR5`, queue numbers, reject reasons, hit/miss/local/remote variants) should be checked as sets, not just as individual rows.

Some descriptions appear inconsistent with names or codes. For example, `UNC_CHA_TxR_VERT_BYPASS.*` rows use the brief text `CMS Vertical ADS Used`, while their public description says they count packets bypassing vertical egress. These may be inherited vendor strings, but they are worth preserving or validating against source material before "cleaning up."

The early user-facing LLC aliases depend on `Filter` values in addition to `EventCode` and `UMask`. Dropping the `Filter` field would make them broader TOR insert events rather than the intended MMIO/uncacheable/streaming-store aliases.

`ScaleUnit: 64Bytes` on streaming-store reference aliases changes how consumers understand the count. Similar scale metadata may appear in later chunks and should be merged consistently.

Because the file is part of a model directory, changes can interact with metrics in `clx-metrics.json` and `metricgroups.json` if those metrics refer to these event names.

## Unresolved Cross-Chunk References

The `UNC_CHA_TxR_VERT_CYCLES_FULL.AD_AG0` object begins at line 5919 and is incomplete at line 5928. Its closing fields and following sibling events are in the next chunk.

The rest of the `UNC_CHA_TxR_VERT_CYCLES_FULL` family is outside this range. Event names visible immediately after the boundary include `AD_AG1`, `AK_AG0`, `AK_AG1`, `BL_AG0`, `BL_AG1`, and `IV`, so whole-family validation requires the next chunk.

Later chunks are needed to cover remaining vertical transgress families, any non-CHA or later uncore-cache event families, the final array closing bracket, and whole-file JSON validity.

Whole-file research should verify whether any metrics in `clx-metrics.json` reference event names defined in this chunk, especially the derived `LLC_MISSES.*`, `LLC_REFERENCES.*`, `UNC_CHA_TOR_INSERTS.*`, and `UNC_CHA_TOR_OCCUPANCY.*` families.


### chunk_7c9d9d8ff173_0002 lines 5929-12829

# Chunk Research: chunk_7c9d9d8ff173_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`
Line range: 5929-12829

## Scope

This chunk is a middle slice of the Cascade Lake Xeon `uncore-cache.json` PMU event table. It is data-only JSON content consumed by perf's PMU event generator; it contains no executable functions, classes, macros, or direct runtime control flow.

The requested boundaries are not aligned to JSON object boundaries. Line 5929 is only the closing brace for `UNC_CHA_TxR_VERT_CYCLES_FULL.AD_AG0`, whose fields start before this chunk at line 5919. Lines 12826-12829 start `UNC_H_WRITE_NO_CREDITS.MC1_SMI1`, which continues after the requested end through line 12836. Counting overlapping records, the slice touches 633 event objects; 631 are fully contained in the line range.

The main semantic content is:

- Modern `UNC_CHA_*` CHA uncore-cache events for vertical ring egress, UPI credits, vertical ring utilization, writeback push, write-credit stalls, and external snoop responses.
- Deprecated legacy aliases using `UNC_C_*` and `UNC_H_*` names. These mostly redirect users to newer `UNC_CHA_*` event names through `BriefDescription` text.
- A uniform PMU unit of `CHA`, so `jevents.py` maps the generated PMU name to `uncore_cha`.

## APIs And Data Defined

Each event object is part of perf's JSON event API. The fields visible here are `BriefDescription`, `Counter`, `Deprecated`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.

For fully contained records:

- There are 631 complete objects: 99 current events and 532 deprecated aliases.
- All complete events use `Counter: "0,1,2,3"`, `PerPkg: "1"`, `Unit: "CHA"`, and, except for one deprecated clockticks alias without an `EventCode`, an `EventCode` plus `UMask` pair.
- Current event families in this range include:
  - `UNC_CHA_TxR_VERT_CYCLES_FULL`, `UNC_CHA_TxR_VERT_CYCLES_NE`, `UNC_CHA_TxR_VERT_INSERTS`, `UNC_CHA_TxR_VERT_NACK`, `UNC_CHA_TxR_VERT_OCCUPANCY`, and `UNC_CHA_TxR_VERT_STARVED`.
  - `UNC_CHA_UPI_CREDITS_ACQUIRED` and `UNC_CHA_UPI_CREDIT_OCCUPANCY`.
  - `UNC_CHA_VERT_RING_AD_IN_USE`, `UNC_CHA_VERT_RING_AK_IN_USE`, `UNC_CHA_VERT_RING_BL_IN_USE`, and `UNC_CHA_VERT_RING_IV_IN_USE`.
  - `UNC_CHA_WB_PUSH_MTOI`, `UNC_CHA_WRITE_NO_CREDITS`, and `UNC_CHA_XSNP_RESP`.
- The current event encodings cover fixed event codes such as `0x90` through `0x93`, `0x98`, `0x9A`, `0x38`, `0x3B`, `0xA6`, `0xA8`, `0xAA`, `0xAC`, `0x56`, `0x5A`, and `0x32`, with subevents selected by `UMask`.
- Deprecated alias families include legacy `UNC_C_*` and `UNC_H_*` names for LLC lookup/victims, TOR inserts/occupancy, CHA agent credits, bypasses, ring use and starvation, RxC/RxR queue activity, snoops and snoop responses, TxR horizontal/vertical traffic, write/read no-credit events, and related cache-home-agent counters.

The generated API surface after `jevents.py` is a set of `struct pmu_event` rows. `EventName` becomes the lower-case event alias, `EventCode` and `UMask` become the event selector string, `BriefDescription` becomes `.desc`, `PublicDescription` becomes `.long_desc` when present, `Unit: "CHA"` becomes `.pmu = "uncore_cha"`, and `PerPkg`/`Deprecated` populate boolean flags.

## Control Flow

This JSON chunk has no internal branches or call flow. Its control-flow impact is through build-time generation and runtime lookup:

1. `tools/perf/pmu-events/jevents.py` traverses the model directory, parses this `.json` file, and constructs `JsonEvent` objects.
2. `JsonEvent` canonicalizes names and numeric values, maps `Unit: "CHA"` to the Linux PMU name `uncore_cha`, and records deprecation and per-package flags.
3. The generated `pmu-events.c` compiles these rows into perf's event tables.
4. At runtime, perf finds the table for the running CPU model and exposes aliases through functions such as `pmu_events_table__for_each_event()` and `pmu_events_table__find_event()`.
5. User commands such as `perf stat -e unc_cha_txr_vert_inserts.ad_ag0` resolve the alias to an uncore CHA event selector and umask.

Deprecated rows remain part of the lookup path unless filtered by presentation code. Their `BriefDescription` text is the only chunk-local link to the replacement `UNC_CHA_*` name; there is no structured `ReplacedBy` field.

## State And Data Effects

The chunk does not mutate state itself. The state it defines for generated perf tables includes:

- PMU selector state: event code and umask values used to program CHA uncore counters.
- Counter eligibility: all visible rows target CHA counters `0,1,2,3`.
- Aggregation scope: `PerPkg: "1"` means these events are package-scoped.
- Display and compatibility state: `Deprecated: "1"` marks legacy aliases, while `Experimental: "1"` marks most visible events as experimental.
- Documentation state: current events usually include `PublicDescription`; deprecated aliases usually omit it and instead use `BriefDescription` to point at the replacement name.

Hardware state affected by consumers is limited to performance monitoring configuration and reads. The events describe observation points in the CHA/cache-home-agent mesh, including Common Mesh Stop egress occupancy/full/not-empty/starvation, UPI credit occupancy/acquisition, vertical ring AD/AK/BL/IV use, writeback push destinations, memory-controller/SMI write-credit shortages, and external snoop response classifications.

## Dependencies

- `tools/perf/pmu-events/README` defines the PMU JSON contract and states that `jevents` generates `pmu-events.c` before the perf binary is built.
- `tools/perf/pmu-events/jevents.py` is the immediate parser/generator dependency. Its `JsonEvent` class consumes the fields in this chunk and maps `CHA` to `uncore_cha`.
- `tools/perf/pmu-events/pmu-events.h` defines `struct pmu_event`, including `name`, `event`, `desc`, `long_desc`, `pmu`, `perpkg`, and `deprecated`, which correspond to fields produced from this JSON.
- `tools/perf/pmu-events/arch/x86/cascadelakex/mapfile.csv` maps Cascade Lake Xeon CPU IDs to this event directory, making this file part of the generated table for those models.
- Perf runtime lookup/listing code depends on the generated table, including `pmu_events_table__for_each_event()` and `pmu_events_table__find_event()`.
- The actual availability of these aliases depends on Linux uncore PMU support for `uncore_cha` and on the target hardware exposing Cascade Lake Xeon CHA counters.

## Risks And Invariants

- Object-boundary risk: the requested line slice is not standalone JSON. Any chunk-local parser must include neighboring lines or treat the first and last records as partial.
- Alias replacement risk: deprecated records encode replacement information only in free text. Tooling that wants to follow aliases must parse strings such as `This event is deprecated. Refer to new event UNC_CHA_...`, which is fragile.
- Encoding correctness is critical. A wrong `EventCode` or `UMask` silently programs the wrong uncore counter while preserving a valid alias name.
- Name stability is part of the user-facing perf API. Renaming either current `UNC_CHA_*` events or deprecated `UNC_H_*`/`UNC_C_*` aliases can break scripts that use symbolic event names.
- `Experimental: "1"` is pervasive in this chunk, so downstream tests or documentation should not assume these events have the same stability as non-experimental core events.
- The `BriefDescription` for `UNC_CHA_TxR_VERT_CYCLES_FULL.*` says the queue was "Not Full" even though the event name and brief title say "Is Full". This contradiction is visible in the data and should be validated against Intel's source tables before anyone edits semantics.
- Deprecated rows generally omit `PublicDescription`; consumers must tolerate missing long descriptions.
- The single deprecated `UNC_C_CLOCKTICKS` row has no visible `EventCode`, so generation relies on `jevents.py` defaulting missing event code to zero. That may be intentional but is an outlier relative to the surrounding table.
- Repeated event codes across families are expected because umasks select subevents. Duplicate event-code checks must include `EventName` and `UMask`.

## Unresolved Cross-Chunk References

- The chunk begins with only the closing line of `UNC_CHA_TxR_VERT_CYCLES_FULL.AD_AG0`; its actual fields are in the previous chunk at lines 5919-5928.
- The chunk ends inside `UNC_H_WRITE_NO_CREDITS.MC1_SMI1`; its `EventCode`, `EventName`, `Experimental`, `PerPkg`, `UMask`, `Unit`, and closing brace are after the requested range at lines 12830-12836.
- The current event family immediately before this chunk includes `UNC_CHA_TxR_VERT_BYPASS.*`, ending at line 5918, and is referenced by deprecated aliases inside this chunk.
- Additional deprecated `UNC_H_XSNP_RESP.*` aliases continue after line 12829, so the full deprecated replacement block for external snoop responses is outside this chunk.
- Replacement targets named in deprecated `BriefDescription` strings are partly inside this chunk and partly outside it; a merged per-file view is needed to verify every target exists exactly once.


### chunk_9fc83f3776fc_0003 lines 12830-13057

# Chunk Research: chunk_9fc83f3776fc_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-cache.json`
Line range: 12830-13057

## Scope and Role

This chunk is the final segment of the CascadelakeX uncore cache PMU event table. It is JSON data consumed by Linux perf's PMU event tooling; it contains no functions, classes, executable control flow, or local state mutation.

The requested range begins inside the tail of one deprecated `UNC_H_WRITE_NO_CREDITS.MC1_SMI1` event object and then contains a complete block of deprecated `UNC_H_XSNP_RESP.*` event aliases. The file closes with the top-level JSON array terminator at line 13057.

## Visible APIs and Event Records

- Lines 12830-12836 expose the trailing fields of `UNC_H_WRITE_NO_CREDITS.MC1_SMI1`: `EventCode` `0x5A`, `UMask` `0x2`, `Unit` `CHA`, `Counter` availability inherited from the preceding lines, and `PerPkg`/`Experimental` set to `"1"`. Its `BriefDescription`, `Counter`, and `Deprecated` fields start just before this chunk.
- Lines 12837-13056 define 20 complete deprecated `UNC_H_XSNP_RESP.*` aliases. Every visible `UNC_H_XSNP_RESP` record has `Counter` `"0,1,2,3"`, `Deprecated` `"1"`, `EventCode` `"0x32"`, `Experimental` `"1"`, `PerPkg` `"1"`, and `Unit` `"CHA"`.
- The `BriefDescription` of each complete record points users to the matching renamed `UNC_CHA_XSNP_RESP.*` event, preserving the same suffix while changing the prefix from `UNC_H` to `UNC_CHA`.
- The complete `UNC_H_XSNP_RESP` aliases cover four requester/source groups: `ANY`, `CORE`, `EVICT`, and `EXT`.
- Each requester/source group covers five response forms: `RSPI_FWDFE`, `RSPI_FWDM`, `RSPS_FWDFE`, `RSPS_FWDM`, and `RSP_HITFSE`.
- The visible `UMask` values encode the source group and response subtype. For example, `CORE_*` values are in the `0x40`/`0x50` range, `EVICT_*` in the `0x80`/`0x90` range, `EXT_*` in the `0x20`/`0x30` range, and `ANY_*` in the `0xe0`/`0xf0` range.

## Control Flow

There is no runtime control flow in this chunk. At build or runtime, perf's event-table readers parse the surrounding JSON array and expose each object as a named event descriptor.

The practical dispatch path is data-driven: users or tools request an `EventName`; perf resolves the matching JSON object for the CascadelakeX PMU map, programs the listed `EventCode` and `UMask` on counters `0,1,2,3` for the `CHA` uncore unit, and reports the event at package scope because `PerPkg` is set.

Deprecation flow is also declarative. The old `UNC_H_*` names remain present for compatibility, but the `Deprecated` flag and `BriefDescription` steer consumers toward the corresponding `UNC_CHA_*` names.

## State and Data Model

- The top-level file state is a JSON array of PMU event objects. This chunk terminates that array.
- Event objects are flat key/value maps with string-valued numeric fields, matching the pmu-events JSON schema style used throughout `tools/perf/pmu-events`.
- The visible records model uncore CHA events for CascadelakeX. `Unit: "CHA"` binds these events to the cache/home-agent PMU rather than to core PMUs.
- `Counter: "0,1,2,3"` declares the programmable counter set on which these events may be scheduled.
- `PerPkg: "1"` indicates package-level aggregation semantics for these uncore events.
- `Experimental: "1"` marks these events as experimental in the event metadata, even though the aliases are also deprecated.
- `Deprecated: "1"` is present on all complete `UNC_H_XSNP_RESP` records and on the partial `UNC_H_WRITE_NO_CREDITS.MC1_SMI1` object through its preceding line.

## Dependencies

- The chunk depends on the surrounding JSON array opening and prior event objects for syntactic completeness; the first visible object is incomplete without lines 12826-12829, and the file as a whole depends on the opening `[` at line 1.
- Perf's pmu-events parser and generated event tables depend on exact key names such as `EventName`, `EventCode`, `UMask`, `Unit`, `PerPkg`, `Deprecated`, and `Experimental`.
- Runtime meaning depends on the Linux perf uncore PMU code for Intel CascadelakeX CHA events, which interprets `EventCode`/`UMask` and maps `Unit: "CHA"` to actual PMU devices.
- The deprecated aliases depend on the replacement `UNC_CHA_WRITE_NO_CREDITS.*` and `UNC_CHA_XSNP_RESP.*` events elsewhere in the same file or adjacent chunks for the preferred API surface.
- Hardware interpretation depends on Intel uncore event encoding for CHA cross-snoop responses and write-credit stalls; this JSON stores encodings but does not define hardware semantics.

## Risks and Invariants

- The range starts mid-object. A chunk-only parser would see invalid JSON because lines 12830-12836 omit the object's opening brace and fields before `EventCode`.
- The chunk ends the file. Any merged report should note that no later chunk can complete additional records after line 13057.
- Deprecated aliases are still behaviorally significant. Removing them can break scripts or dashboards that use old `UNC_H_*` event names, even though the metadata recommends `UNC_CHA_*`.
- The visible `BriefDescription` strings are the only in-band mapping from old `UNC_H_XSNP_RESP.*` names to new `UNC_CHA_XSNP_RESP.*` names. Automated migration should preserve suffixes exactly and should not infer broader renames without checking the rest of the file.
- All numeric encodings are stored as strings. Consumers must parse `"0x32"`, `"0xe4"`, and similar values as numeric PMU encodings where needed, not as decimal text.
- Because all complete events share `EventCode` `0x32`, the `UMask` is the distinguishing selector. Incorrect deduplication on event code alone would collapse distinct cross-snoop response events.
- `Experimental` and `Deprecated` are independent flags here. Tooling should not assume an experimental event is current, nor that a deprecated event is non-programmable.

## Unresolved Cross-Chunk References

- Lines immediately before 12830 are needed to fully describe `UNC_H_WRITE_NO_CREDITS.MC1_SMI1`, including its deprecation notice and replacement `UNC_CHA_WRITE_NO_CREDITS.MC1_SMI1`.
- Earlier chunks are needed to locate the preferred `UNC_CHA_XSNP_RESP.*` definitions referenced by every complete record in this range.
- Earlier chunks are needed to determine whether the same `EventCode`/`UMask` pairs are duplicated under non-deprecated names and whether additional `UNC_H_XSNP_RESP` variants precede this final block.
- Perf parser/generator code outside this JSON file is needed to confirm how `Deprecated`, `Experimental`, and `PerPkg` fields are surfaced in `perf list`, generated C tables, and user-facing warnings.

