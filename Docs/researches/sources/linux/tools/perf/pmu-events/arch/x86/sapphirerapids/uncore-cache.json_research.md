# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cache.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e74c1c1ebb43_0001: lines 1-5336
- chunk_dccf71e74e13_0002: lines 5337-7315

## Synthesized Findings

### chunk_e74c1c1ebb43_0001 lines 1-5336

# Chunk Research: chunk_e74c1c1ebb43_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cache.json`
Line range: 1-5336

## Scope

This chunk is the first segment of a 7,315-line Sapphire Rapids uncore cache PMU event JSON file. It begins the top-level JSON array and contains 501 visible `EventName` entries through `UNC_CHA_TOR_INSERTS.PMM`, although the final visible object continues past line 5336 with its closing `Unit` field and object terminator on later lines.

The content is declarative event metadata rather than executable code. Its API surface is the JSON schema consumed by Linux perf's PMU event generation tooling, especially `tools/perf/pmu-events/jevents.py`, which converts JSON event objects into generated C event tables, and metric validation code such as `tools/perf/pmu-events/metric.py`, which loads event names and marks experimental events.

## Data/API Contract

Each event object in this chunk describes one uncore CHA event or subevent. The dominant schema fields are:

- `EventName`: perf-visible symbolic name, generally uppercase and namespaced as `UNC_CHA_<family>.<subevent>`.
- `EventCode`: raw event selector, written as a hex string.
- `UMask`: optional mask or extended mask, also encoded as a string. Some events intentionally omit `UMask`, leaving only the event selector or a parser-provided default.
- `BriefDescription`: short display text used by perf list-style output.
- `PublicDescription`: longer user-facing description; present in 423 of the 501 visible events.
- `Counter`: `"0,1,2,3"` for all visible entries, indicating usable CHA counters.
- `Unit`: `"CHA"` for all complete visible entries, which `jevents.py` maps to the generated PMU name `uncore_cha`.
- `PerPkg`: `"1"` for all visible entries, marking package-level aggregation.
- `Experimental`: present as `"1"` on most visible non-clocktick entries; downstream metric validation records these names in the experimental-event set.

The parser-side contract visible from `jevents.py` is important: `EventCode` becomes `event=<value>`, `UMask` becomes `umask=<value>` when present and nonzero, `Unit` selects the PMU, `BriefDescription` and `PublicDescription` become short and long descriptions, and `PerPkg` is carried into generated event metadata. No `MetricName`, `MetricExpr`, `ScaleUnit`, `Filter`, `MSRIndex`, or derived metric fields are visible in this chunk.

## Event Families Covered

The chunk is entirely CHA uncore-cache metadata. Visible families include:

- Bypass and clocks: `UNC_CHA_BYPASS_CHA_IMC`, `UNC_CHA_CLOCKTICKS`, and `UNC_CHA_CMS_CLOCKTICKS`.
- Coherence and directory behavior: `UNC_CHA_CORE_SNP`, `UNC_CHA_DIR_LOOKUP`, `UNC_CHA_DIR_UPDATE`, `UNC_CHA_DIRECT_GO`, `UNC_CHA_DIRECT_GO_OPC`, `UNC_CHA_EGRESS_ORDERING`, and `UNC_CHA_DISTRESS_ASSERTED`.
- HitMe cache tracking: `UNC_CHA_HITME_LOOKUP`, `UNC_CHA_HITME_HIT`, `UNC_CHA_HITME_MISS`, and `UNC_CHA_HITME_UPDATE`.
- iMC traffic: `UNC_CHA_IMC_READS_COUNT`, `UNC_CHA_IMC_WRITES_COUNT`, and read-credit pressure events under `UNC_CHA_READ_NO_CREDITS`.
- LLC and snoop-filter activity: `UNC_CHA_LLC_LOOKUP` and `UNC_CHA_LLC_VICTIMS`, including MESF state filters, local/remote filters, demand/prefetch/RFO/code/data/read/write breakdowns, and miss/all/hit-oriented aggregate masks.
- PMM and memory-mode behavior: `UNC_CHA_PMM_MEMMODE_NM_INVITOX`, `UNC_CHA_PMM_MEMMODE_NM_SETCONFLICTS`, `UNC_CHA_PMM_MEMMODE_NM_SETCONFLICTS2`, `UNC_CHA_PMM_QOS`, and `UNC_CHA_PMM_QOS_OCCUPANCY`.
- Request and queue pressure: `UNC_CHA_REQUESTS`, `UNC_CHA_RxC_INSERTS`, many `UNC_CHA_RxC_*_REJECT` and `UNC_CHA_RxC_*_RETRY` families, and `UNC_CHA_RxC_OCCUPANCY`.
- Snoop traffic and responses: `UNC_CHA_SNOOPS_SENT`, `UNC_CHA_SNOOP_RESP`, `UNC_CHA_SNOOP_RESP_LOCAL`, and `UNC_CHA_SNOOP_RSP_MISC`.
- TOR insert classifications: the largest visible family, `UNC_CHA_TOR_INSERTS`, starts at line 3693 and has 158 visible entries by line 5336. It covers all, DDR, hit/miss, eviction, IA, IO, IRQ/IPQ, local/remote, PMM, CXL accelerator, opcode-match, memory target, transaction type, and LLC-hit/miss combinations.

## Control Flow and Consumption

There is no runtime branch or function flow in the JSON file itself. The practical control flow is external:

1. `jevents.py` loads this file as part of the Sapphire Rapids PMU event directory.
2. Each JSON object is constructed into a `JsonEvent`.
3. `Unit: "CHA"` is canonicalized to `uncore_cha`.
4. `EventCode` is parsed into the base raw config selector.
5. Optional fields such as `UMask` are appended to the encoded event string when present and nonzero.
6. Descriptions, package aggregation, metric fields if any, and experimental/deprecated markers are stored into generated event metadata.
7. The generated tables are compiled into perf and surfaced by commands that list or select PMU events.

Because the object order groups many subevents by shared `EventCode`, perf users can choose named subevents without hand-writing raw event/umask encodings. The file does not itself enforce mutual exclusion, event grouping, counter scheduling, or formula derivation; those concerns are handled by perf and the PMU driver/runtime.

## State and Encodings

The main state encoded here is hardware-event identity and filtering state:

- Repeated `EventCode` values define hardware families, while subevents vary by `UMask`.
- Some `UMask` values are small bitmasks such as `0x1`, `0x2`, or `0xf2`; many TOR insert entries use wide extended masks such as `0xc817fe01` or `0x10c8078201`.
- Subevent names encode dimensions such as requester (`IA`, `IO`), source/locality (`LOCAL`, `REMOTE`), outcome (`HIT`, `MISS`), transaction (`DRD`, `RFO`, `ITOM`, `WCIL`, `PCIRDCUR`), memory target (`DDR`, `PMM`, `CXL_ACC`), and cache/coherence state (`E`, `S`, `M`, `MESF`, `SF_*`).
- All visible complete entries target CHA counters `0,1,2,3` and package aggregation via `PerPkg`.
- `Experimental: "1"` is common, so downstream tools may present many of these as experimental rather than stable public counters.

## Dependencies

This data depends on the Linux perf PMU-events pipeline and its expected JSON keys. Key visible consumers/dependencies include:

- `sources/linux/tools/perf/pmu-events/jevents.py`, which parses these JSON objects and emits generated C data.
- `sources/linux/tools/perf/pmu-events/metric.py`, which loads event names, PMU units, and experimental status for metric validation.
- Generated perf PMU event tables included through `tools/perf/pmu-events/pmu-events.h`.
- Perf runtime PMU lookup and formatting code under `tools/perf/util/pmu.c` and list output under `tools/perf/builtin-list.c`.
- Sapphire Rapids model mapping outside this chunk, which must select the `arch/x86/sapphirerapids` event directory for the right CPU model.

The chunk has no local includes, function calls, imports, or build logic. Its dependency is schema compatibility and semantic consistency with the kernel/perf PMU descriptions for Intel Sapphire Rapids CHA uncore counters.

## Risks and Edge Cases

- The requested chunk ends mid-object. Line 5336 includes `PublicDescription` for `UNC_CHA_TOR_INSERTS.PMM`; the `Unit` field and object close are on subsequent lines. A chunk-only parser would fail unless it is boundary-aware.
- Some visible events omit `UMask`, including several `_F`, selector-style, or generic filters such as `ANY_F`, `LOCAL_F`, `MATCH_OPC`, and `PMM`. In `jevents.py`, missing `UMask` means no `umask=` term is appended. This may be intentional, but it is a semantic risk if a mask was expected.
- Descriptions are highly repetitive and sometimes less precise than names. For example, several TOR insert records reuse broad text, and the visible `UNC_CHA_TOR_INSERTS.PMM` brief says `PMM Access` while its public description says `PM Access`.
- The data contains many wide extended masks. Any consumer assuming narrow 8-bit umasks would mishandle TOR insert and CXL accelerator entries.
- Event names are lowercased by `jevents.py` for generated names, while metric validation records original names. Cross-tool comparisons need to account for casing conventions.
- Because most entries are marked experimental, downstream users may treat these counters as less stable. Tests or tooling that expect only non-experimental events could skip much of this chunk.
- Repeated `EventCode` values with many subevents are expected, not duplicates. Duplicate detection must consider the full event name and encoded event string, not `EventCode` alone.

## Unresolved Cross-Chunk References

- `UNC_CHA_TOR_INSERTS.PMM` begins in this chunk but closes after line 5336. The next chunk must include line 5337 and the object terminator to complete it.
- The `UNC_CHA_TOR_INSERTS` family continues past this chunk with additional subevents such as `PREMORPH_OPC` and `PRQ_IOSF`, so whole-family summaries require later chunks.
- The top-level JSON array opened at line 1 is not closed in this chunk; full-file validity depends on later chunks.
- CPU model selection, mapfile integration, generated table output, and any metric definitions that refer to these event names are outside this chunk.


### chunk_dccf71e74e13_0002 lines 5337-7315

# Chunk Research: chunk_dccf71e74e13_0002

Source: `sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cache.json`
Line range: 5337-7315

## Scope and Structure

This chunk covers the tail of the Sapphire Rapids uncore-cache PMU event table for the CHA unit. It starts at line 5337, which is the final `"Unit": "CHA"` field of the preceding `UNC_CHA_TOR_INSERTS.PMM` object, then contains complete JSON objects from `UNC_CHA_TOR_INSERTS.PREMORPH_OPC` through `UNC_CHA_XPT_PREF.SENT1`, and ends with the closing `]` of the file.

The file is a JSON array of perf event descriptor objects consumed by Linux perf's pmu-events tooling. There is no executable code in this chunk, but each object acts as an API record for perf event aliases. The JSON validates as a complete file.

## APIs and Data Contracts

Each complete event object in this range uses the perf PMU event-map schema:

- `EventName`: user-facing perf alias, for example `UNC_CHA_TOR_OCCUPANCY.IA_MISS_DRD_REMOTE`.
- `EventCode`: raw event selector value. This chunk uses `0x35`, `0x36`, `0x56`, `0x5a`, and `0x6f`.
- `UMask`: optional subevent selector. Several opcode/target qualifier entries omit `UMask`, apparently because the value is supplied through extended umask or external filtering semantics.
- `Counter`: hardware counters that may count the event. TOR occupancy entries generally use counter `0`; tail events such as inserts, WbPushMtoI, write-credit stalls, and XPT prefetches use `0,1,2,3`.
- `Unit`: always `CHA` in this chunk.
- `PerPkg`: always `1`, so these are modeled as package-scoped uncore events.
- `Experimental`: present on most objects, but not every TOR occupancy entry. Consumers must not assume the key is always present.
- `BriefDescription` and `PublicDescription`: documentation strings shown to perf users.

## Event Families

Lines 5340-5429 complete the `UNC_CHA_TOR_INSERTS` family for event code `0x35`. These count successful inserts into the table of requests (TOR), with qualifiers for premorphed opcode matching, PRQ IOSF/non-IOSF, remote targets, all remote traffic, remote snoops, RRQ, snoops from remote, and WBQ.

Lines 5437-7159 define `UNC_CHA_TOR_OCCUPANCY` for event code `0x36`. These accumulate, on each cycle, the number of valid TOR entries matching the given subevent. The family covers broad all/hit/miss selectors; local IA traffic; local IO traffic; opcode-specific IA and IO requests; local vs remote home/target variants; DDR/PMM/CXL accelerator memory variants; and aggregate selectors such as local target, remote target, PRQ, RRQ, WBQ, IPQ, IRQ, ISOC, MMIO, MMCFG, NearMem, NonCoherent, NotNearMem, and opcode/premorphed-opcode matching.

Lines 7162-7181 define `UNC_CHA_WB_PUSH_MTOI` for event code `0x56`, distinguishing WbPushMtoI requests pushed to LLC (`UMask 0x1`) from those pushed to memory (`UMask 0x2`).

Lines 7184-7247 define `UNC_CHA_WRITE_NO_CREDITS` for event code `0x5a`, one subevent per memory controller `MC0` through `MC5`, with masks `0x1`, `0x2`, `0x4`, `0x8`, `0x10`, and `0x20`. These count times when the CHA cannot send writes into the iMC because write credits are unavailable.

Lines 7250-7314 define `UNC_CHA_XPT_PREF` for event code `0x6f`. The six subevents distinguish sent prefetches on channel/path `0?` or `1?`, and drops caused by AD CMS write-port conflict or missing XPT AD egress credits.

## Control Flow and State

There is no imperative control flow here. Runtime behavior is driven by perf's event resolution pipeline: perf loads the JSON event table for the Sapphire Rapids x86 architecture, maps `EventName` aliases to raw PMU encodings, and programs the CHA uncore PMU counters using `EventCode`, `UMask`, unit, package scope, and counter constraints.

The effective state encoded by this chunk is:

- CHA TOR insert and occupancy selector state, including source type, target locality, hit/miss state, memory technology, and opcode class.
- Package-level aggregation state via `PerPkg`.
- Hardware counter availability via `Counter`.
- Experimental status for events where `Experimental` is present.
- The closing JSON array state at line 7315; this chunk terminates the source file.

## Dependencies

This data depends on the Linux perf pmu-events parser accepting the x86 JSON event schema and the Sapphire Rapids uncore CHA PMU exposing the documented event selectors. Consumers also depend on perf's handling of extended umask values: many TOR occupancy masks are wider than a simple 8-bit mask, for example CXL-related selectors using values such as `0x10c8178201`.

Semantic dependencies are hardware-specific. Terms such as TOR, CHA, LLC, snoop filter, IA core, IO device, iMC, CXL accelerator memory, DDR, PMM, NearMem, PRQ, RRQ, WBQ, IPQ, ItoM, DRd, CRd, RFO, WCiL, WCiLF, and WbMtoI are not defined in this chunk and require processor PMU documentation or earlier file/report context.

## Risks and Edge Cases

- The chunk begins inside the prior JSON object. Line 5337 belongs to `UNC_CHA_TOR_INSERTS.PMM`, whose object starts at line 5329 outside this range.
- Some entries omit `UMask`, including opcode-match and broad target/memory selectors. Any tooling that assumes every event has `UMask` would mishandle valid records.
- Some `UMask` values exceed traditional 8-bit masks and appear to encode extended qualifiers. Truncating or parsing them into too-small integer widths would corrupt event selection.
- Several `BriefDescription` fields are placeholders or bare event names, especially some `_CXL_ACC_LOCAL` variants.
- Some descriptions contain odd or ambiguous text, such as trailing `T`, repeated clauses, `PM Access` for a PMM event, and `on 0?` / `on 1?` for XPT prefetch paths.
- `Experimental` is inconsistent across entries. Missing `Experimental` should not be interpreted as missing event metadata.
- The IA/IO occupancy aliases are highly similar. Mis-copying one opcode/locality/memory qualifier would create plausible but wrong perf aliases.

## Unresolved Cross-Chunk References

- `UNC_CHA_TOR_INSERTS.PMM` is only partially visible in this chunk; its opening fields are in the previous chunk.
- Earlier `UNC_CHA_TOR_INSERTS` entries before `PREMORPH_OPC` are outside this chunk and are needed to describe the full insert family.
- The source file's opening array and earlier CHA uncore-cache event families are outside this range.
- The meaning of omitted `UMask` values and extended umask opcode-match fields needs corroboration from adjacent chunks or external Sapphire Rapids PMU documentation.
- Final merged reporting should reconcile duplicated or near-duplicated aliases such as `REM_SNPS` and `SNPS_FROM_REM`, and verify whether the description text differences are intentional.

