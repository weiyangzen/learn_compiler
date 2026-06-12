# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_df08e56c16b2_0001: lines 1-5326
- chunk_557d492bd5a3_0002: lines 5327-10853
- chunk_21bf78ef2363_0003: lines 10854-11088

## Synthesized Findings

### chunk_df08e56c16b2_0001 lines 1-5326

# Chunk Research: chunk_df08e56c16b2_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json`
Line range: 1-5326

## Scope

This chunk is the opening slice of the Ice Lake Xeon uncore IO PMU event table used by Linux `perf`. It starts the top-level JSON array and contains 430 complete event objects, from `UNC_IIO_BANDWIDTH_IN.PART0_FREERUN` through `UNC_M2P_AG0_AD_CRD_OCCUPANCY0.TGR2`. The requested range ends at line 5326 inside the next event object, `UNC_M2P_AG0_AD_CRD_OCCUPANCY0.TGR3`, so the chunk is not standalone valid JSON by itself even though the complete source file is valid JSON.

The visible records are data definitions, not executable code. They describe symbolic PMU aliases for Ice Lake Xeon integrated IO (`IIO`), IIO free-running counters (`iio_free_running`), and the beginning of M2PCIe CMS credit counters (`M2PCIe`). Every complete object in this chunk has `PerPkg: "1"`, so the events are intended to be package-scoped uncore aliases rather than per-core aliases.

## APIs And Data Defined

The API surface is the set of perf event aliases exposed after `jevents.py` converts this JSON into generated `pmu-events.c`. The important schema fields visible here are:

- `EventName`: symbolic alias, lowercased by `jevents.py` before emission.
- `EventCode`: raw event selector, including normal IIO selectors such as `0xC0`, `0xC1`, `0x83`, `0x84`, and free-running selector `0xff`.
- `UMask`: unit mask appended as `umask=...` when nonzero.
- `PortMask`: IIO channel/port selector appended by `jevents.py` as `ch_mask=...`.
- `FCMask`: flow-control selector appended as `fc_mask=...`.
- `Counter`: allowed counter set. Most programmable events use `0,1,2,3`, but some groups restrict to `0,1` or `2,3`, and the free-running bandwidth events pin counters `1` through `8`.
- `Unit`: perf PMU name mapping input. Counts in this chunk are 407 `IIO`, 9 `iio_free_running`, and 14 `M2PCIe`.
- `BriefDescription` and `PublicDescription`: short and long text surfaced by `perf list`; 407 of the 430 complete records include `PublicDescription`.
- `Experimental`: marker present on 329 complete records.

Complete visible event-family coverage:

- Lines 2-100: IIO free-running bandwidth parts 0-7, normal `UNC_IIO_CLOCKTICKS`, and free-running IIO clockticks.
- Lines 101-331: PCIe completion-buffer insert and occupancy events for completions with data, including all-parts aliases and per-part aliases.
- Lines 332-1355: `UNC_IIO_DATA_REQ_BY_CPU` data volume requested by CPU for CFG, IO, MEM, and PEER read/write categories, with IOMMU and per-port variants.
- Lines 1356-2241: `UNC_IIO_DATA_REQ_OF_CPU` inbound data requested of CPU for ATOMIC, CMPD, MEM, MSG, and PEER categories.
- Lines 2242-2397: inbound arbitration request and winner events.
- Lines 2398-2661: `UNC_IIO_IOMMU0`, `UNC_IIO_IOMMU1`, and `UNC_IIO_IOMMU3` lookup, hit, miss, cache-fill, invalidation, and access-count aliases.
- Lines 2662-2793: mask match AND/OR events.
- Lines 2794-3081: miscellaneous outstanding/request-target/outbound/PWT aliases, including a deprecated misspelled outstanding-request alias.
- Lines 3082-3263: PCIe completion request categories for cache-line, normal, and pass-through completions.
- Lines 3264-3273: `UNC_IIO_SYMBOL_TIMES`.
- Lines 3274-5170: `UNC_IIO_TXN_REQ_BY_CPU` and `UNC_IIO_TXN_REQ_OF_CPU` transaction-count equivalents for the earlier CPU/IIO request categories.
- Lines 5171-5324: start of M2PCIe CMS Agent0 AD credit acquired and occupancy aliases for transgress IDs.

There are no `MetricName`, `MetricExpr`, or `ScaleUnit` entries in this chunk. It defines raw events only, not derived metrics.

## Control Flow

This chunk has no runtime branches or functions. Its effective control flow is build-time and lookup-time:

1. `tools/perf/pmu-events/jevents.py` reads JSON event records from `tools/perf/pmu-events/arch/...`.
2. For each record, `JsonEvent` maps fields into a generated `pmu_event`: `EventName` becomes the alias name, `BriefDescription`/`PublicDescription` become descriptions, `Unit` is converted to a PMU name, and `EventCode` starts the raw event encoding.
3. Optional event fields are appended in a fixed order. In this chunk, `PortMask` becomes `ch_mask=...`, `FCMask` becomes `fc_mask=...`, and `UMask` becomes `umask=...`.
4. The generated `pmu-events.c` table is compiled into perf. At runtime, perf chooses the Ice Lake Xeon model table through `arch/x86/mapfile.csv` and exposes these aliases through `perf list` and event parsing.
5. When a user selects one of these aliases, perf programs the corresponding uncore PMU instance and masks.

Because the chunk is declarative, ordering mostly affects generated table order and user-facing list order. Semantics come from exact field values and names, especially event code, unit mask, port mask, flow-control mask, PMU unit, and counter constraints.

## State And Data Effects

The JSON itself has no mutable state. Its generated data affects perf-visible state by defining which Ice Lake Xeon uncore IO events can be named and how those names are encoded for kernel PMU programming.

The visible aliases model several kinds of hardware state:

- IIO clock and bandwidth counters, including free-running counters that increment independent of normal programmable counter allocation.
- PCIe completion buffer insertions and occupancy, split by all parts or per port/part.
- CPU-originated requests to card CFG/IO/MEM/peer spaces, counted as either data doublewords or transactions.
- IO-originated requests of CPU, including memory reads/writes, completions with data, atomics, messages, and peer traffic.
- IOMMU cache, lookup, memory-access, and invalidation activity.
- Inbound arbitration pressure and winners.
- Outstanding request occupancy, target matching, outbound issued requests, and symbol times.
- M2PCIe CMS Agent0 AD credit acquisition and occupancy for visible transgress IDs.

The `PortMask` values encode per-part routing. The common all-parts value is `0xFF`/`0xff`, part 0-7 values are `0x01` through `0x80`, and IOMMU-oriented variants use higher masks such as `0x100` and `0x200`. Many data and transaction records pair these masks with `FCMask: "0x07"`, while completion-buffer groups use `FCMask: "0x04"`.

## Dependencies

- `sources/linux/tools/perf/pmu-events/README` documents that `jevents` processes architecture JSON files before perf itself is built and generates `pmu-events.c`.
- `sources/linux/tools/perf/pmu-events/jevents.py` is the direct schema consumer. In the visible implementation, it lowercases `EventName`, stores descriptions, maps `Unit` through `unit_to_pmu`, stores `PerPkg`, and converts `PortMask`, `FCMask`, and `UMask` into encoded event string fields.
- `sources/linux/tools/perf/pmu-events/Build` contains the build rules that generate `pmu-events.c` from PMU event JSON inputs.
- `sources/linux/tools/perf/util/pmu.c`, `sources/linux/tools/perf/util/pmu.h`, `sources/linux/tools/perf/builtin-list.c`, and `sources/linux/tools/perf/util/python.c` consume generated PMU event tables for alias creation, listing, and Python exposure.
- `sources/linux/tools/perf/tests/pmu-events.c` validates generated event-table behavior and description fallback behavior.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps Intel family/model `GenuineIntel-6-6[AC]` to the `icelakex` directory, making this JSON part of the selected Ice Lake Xeon perf event set.

## Risks And Invariants

- The chunk boundary is not object-aligned. A chunk-local JSON parser will fail unless it either reads the whole file or truncates at the last completed object on line 5324.
- Exact field spelling is part of the generator contract. `PortMask`, `FCMask`, `UMask`, `PerPkg`, and `EventName` have known handling in `jevents.py`; misspelling one silently drops generated encoding or metadata.
- `EventName` uniqueness and stable spelling matter because perf users and metric formulas refer to these aliases. The chunk includes `UNC_IIO_NUM_OUSTANDING_REQ_FROM_CPU.TO_IO`, a visible misspelling marked deprecated in its description and aliasing `UNC_IIO_NUM_OUTSTANDING_REQ_FROM_CPU.TO_IO`; both names may be intentionally preserved for compatibility.
- Counter constraints are hardware contract data. Accidentally broadening `Counter` from `0,1` or `2,3` to `0,1,2,3`, or changing free-running counter numbers, could produce aliases perf can name but hardware cannot count correctly.
- Public descriptions are user-facing and sometimes encode port topology. At lines 161-219, several `UNC_IIO_COMP_BUF_INSERTS.CMPD.PART3` through `PART7` descriptions mention mismatched `Part` numbers even though the event names and `PortMask` values identify the intended parts. That may be copied source text, but it is a review risk for documentation accuracy.
- Hex spelling varies by case (`0xC2` and `0xc2`, `0xFF` and `0xff`). `jevents.py` canonicalizes values for generated event strings, so this is likely safe, but string-based validators should normalize numerically.
- All complete records are package-scoped with `PerPkg: "1"`. Removing that field from any record could change aggregation and display semantics for uncore PMUs.
- Many families are generated by repeated masks over part IDs or transaction classes. Copy/paste errors in one row can compile cleanly but point an alias at the wrong port, flow-control class, or event code.
- No metrics are defined here, so downstream metric files that reference these aliases depend on exact raw event names but are not visible in this chunk.

## Unresolved Cross-Chunk References

- The `UNC_M2P_AG0_AD_CRD_OCCUPANCY0.TGR3` object starts at line 5325 and continues after the requested range. Its full field set and closing brace must be read from the next chunk.
- Later M2PCIe credit occupancy/acquired families, additional agents, and any remaining IIO/M2PCIe aliases for this file are outside this chunk.
- The closing `]` for the JSON array is outside this chunk, so whole-file validity, duplicate-name checks across the full table, and final object ordering require later chunks.
- Cross-file metrics that may reference these events are not present in `uncore-io.json`; they would need to be checked in neighboring Ice Lake Xeon metric JSON files.
- The actual kernel PMU driver support for `IIO`, `iio_free_running`, and `M2PCIe` units is outside this JSON. This chunk only defines perf aliases and raw encodings, not PMU discovery or programming code.


### chunk_557d492bd5a3_0002 lines 5327-10853

# Chunk Research: chunk_557d492bd5a3_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json`
Line range: 5327-10853

## Scope

This chunk is a middle slice of the Ice Lake Xeon uncore I/O PMU event catalog used by Linux `perf`. It contains JSON event-map entries for the `M2PCIe` unit, almost entirely under the `UNC_M2P_*` namespace. The visible range starts inside the object for `UNC_M2P_AG0_AD_CRD_OCCUPANCY0.TGR3` and ends inside the object for `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN`, so the range is not standalone valid JSON.

Within the requested lines there are 515 visible `EventName` fields, 515 `EventCode` fields, 510 `UMask` fields, 514 `BriefDescription` fields, and 388 `PublicDescription` fields. The missing first `BriefDescription` and the incomplete final `UMask`/`Unit` are boundary effects; other missing `PublicDescription` fields are real catalog sparseness in the visible objects.

## APIs And Data Defined

The chunk defines data consumed as perf event aliases, not callable code. Each event object maps a user-facing perf event name to raw PMU selector fields:

- `EventName`: the exported alias, for example `UNC_M2P_CLOCKTICKS`, `UNC_M2P_P2P_CRD_OCCUPANCY.ALL`, or `UNC_M2P_TxR_VERT_STARVED1.AKC_AG1`.
- `EventCode`: the raw event-select value, with values in this chunk including `0x01`, `0x14`-`0x19`, `0x23`-`0x25`, `0x2d`/`0x2D`, `0x32`-`0x49`, `0x82`-`0x9e`, `0xa0`-`0xbb`, `0xc0`, `0xd0`-`0xd7`, and `0xe0`-`0xe6`.
- `UMask`: sub-event selector bits for most events. Some base clock/source events omit it.
- `Counter`: mostly `0,1,2,3`, with a smaller set restricted to `0,1`.
- `Unit`: `M2PCIe` for complete objects in this chunk.
- `PerPkg`: `1` for package-scoped uncore counting.
- `Experimental`: `1` for nearly every complete event visible here, indicating the aliases are marked experimental.
- `BriefDescription` and optional `PublicDescription`: human-facing text shown by perf tooling and generated docs.

Major visible event families include:

- Agent transgress credit occupancy/acquisition for AD and BL traffic: `UNC_M2P_AG0_*` and `UNC_M2P_AG1_*`, split across numbered groups for transgress indices.
- General M2P and CMS clock ticks: `UNC_M2P_CLOCKTICKS` and `UNC_M2P_CMS_CLOCKTICKS`.
- Distress and ordering events: `UNC_M2P_DISTRESS_ASSERTED.*` and `UNC_M2P_EGRESS_ORDERING.*`.
- Horizontal ring usage by ring type and direction: `UNC_M2P_HORZ_RING_AD_IN_USE`, `AK_IN_USE`, `AKC_IN_USE`, `BL_IN_USE`, and `IV_IN_USE`.
- IIO and P2P credit transfer events, including local and remote dedicated/shared credit taken, returned, wait, occupancy, received, and reject events.
- Ring bounce, sink-starvation, and source-throttle events.
- Receive-side CMS events: `UNC_M2P_RxC_*` and `UNC_M2P_RxR_*` for cycles not empty, inserts, occupancy, bypass, busy starvation, and credit starvation.
- Stall events for missing horizontal transgress credits, partitioned by AD/BL, agent 0/1, and transgress number.
- Transmit-side CMS events: `UNC_M2P_TxC_*`, horizontal egress `UNC_M2P_TxR_HORZ_*`, and vertical egress `UNC_M2P_TxR_VERT_*` families for occupancy, inserts, cycles full/not-empty, NACKs, ADS used, bypass, and starvation.
- The first visible vertical ring usage event, `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN`, begins at the end of the chunk and continues after line 10853.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect:

1. Perf's PMU event tooling parses the JSON table for the `icelakex` architecture.
2. The event aliases become available to `perf list`, `perf stat`, and related tools for matching user-provided names.
3. When a user selects one of these aliases, perf resolves `EventCode`, `UMask`, unit, package-scope, and counter constraints into PMU programming parameters.
4. Kernel and userspace perf paths then program the matching uncore M2PCIe PMU counters and report counts.

The ordering in this JSON is mostly catalog organization by hardware block and event family. It is not algorithmic control flow, but duplicate or missing aliases affect lookup and generated event tables.

## State And Data Effects

The chunk itself has no mutable state. It describes hardware counter state that perf may later sample:

- All complete events target the `M2PCIe` uncore PMU unit and are package-level (`PerPkg: 1`).
- Most events can use counters `0,1,2,3`; P2P credit occupancy, TxC credit, and TxC cycles-not-empty events in this range are restricted to counters `0,1`.
- Event-code and umask combinations select different hardware accounting domains: transgress credit pools, CMS ingress/egress queues, horizontal and vertical mesh rings, IIO/UPI/P2P credit movement, distress assertion, starvation, bypass, NACK, and occupancy states.
- Aggregate masks such as `0x11` and `0x44` encode "All == Credited + Uncredited" style events in several RxR and TxR horizontal families. These are meaningful combined masks, not necessarily duplicates.
- Clock tick events and a few source/throttle or aggregate events omit `UMask`, so consumers must allow raw event aliases without a mask field.

## Dependencies

- The file is part of the Linux perf PMU event database under `tools/perf/pmu-events/arch/x86/icelakex/`.
- It depends on perf's JSON event parser and generated PMU event table pipeline accepting the standard fields used here: `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `Experimental`, and descriptions.
- The semantics depend on Ice Lake Xeon uncore M2PCIe hardware. The JSON does not define the PMU implementation; it names hardware encodings documented elsewhere.
- Neighboring chunks of the same file provide the opening array/object context, preceding `UNC_M2P_AG0_AD_CRD_OCCUPANCY0` entries, following `UNC_M2P_VERT_RING_AD_IN_USE` entries, and the closing JSON syntax.
- Cross-file consumers include perf list/stat alias handling, generated C tables under `tools/perf/pmu-events`, and any scripts validating event-map JSON.

## Risks And Invariants

- This requested slice starts and ends mid-object. Chunk-local JSON validation will fail unless validation includes surrounding lines.
- `EventCode` casing is inconsistent for equivalent hex style in at least `0xAF` versus `0xaf` and `0x2D` versus `0x2d`. Numeric parsing should tolerate this, but string-based diffing or normalization checks may flag churn.
- Some descriptions appear copied or inconsistent with their event names. For example, `UNC_M2P_AG1_BL_CRD_ACQUIRED0.TGR6` and `.TGR7` have descriptions mentioning transgress 4 and 5; `UNC_M2P_TxR_VERT_STARVED1.TGC` has AKC Agent 0 text despite the `TGC` suffix.
- `UNC_M2P_TxR_HORZ_STARVED.AD_ALL` and `.AD_UNCRD` both use `UMask: 0x1`, and `BL_ALL` and `BL_UNCRD` both use `UMask: 0x4`. This may be intentional hardware aliasing or a data issue; a merged review should compare adjacent architecture tables or vendor source data.
- Many objects intentionally lack `PublicDescription`, especially local/remote P2P and credit-transfer families. Tools must fall back to `BriefDescription`.
- Some events omit `UMask` entirely, including clock tick style events and `UNC_M2P_RxR_CRD_STARVED_1`. Consumers should not assume every event has both `EventCode` and `UMask`.
- The event family naming is highly regular. Manual edits risk breaking discoverability through small suffix mistakes such as `_0` versus `_1`, `AG0` versus `AG1`, `AD` versus `BL`, or horizontal versus vertical variants.
- All visible complete rows use `Experimental: 1`; changing that flag would alter how users interpret support stability.

## Unresolved Cross-Chunk References

- Lines before 5327 contain the `BriefDescription` and object start for the first visible event, plus earlier `UNC_M2P_AG0_AD_CRD_OCCUPANCY0` transgress entries.
- Lines after 10853 contain the remainder of `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN`, additional vertical ring in-use variants, and the rest of the JSON file.
- Whole-file validation is needed to confirm there are no duplicate `EventName` aliases, malformed trailing commas, or schema inconsistencies outside this slice.
- Hardware-accurate verification of suspicious descriptions and duplicate masks requires comparison with adjacent x86 architecture PMU event files or the authoritative Intel uncore event source.
- The exact perf code paths that parse this JSON and generate runtime tables are outside this chunk, so parser tolerance for missing `PublicDescription`, missing `UMask`, and hex-case variation is inferred from the standard perf PMU event schema rather than proven locally.


### chunk_21bf78ef2363_0003 lines 10854-11088

# Chunk Research: chunk_21bf78ef2363_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json`
Line range: 10854-11088

## Scope

This chunk is the final slice of the Ice Lake Xeon uncore I/O PMU event JSON file. It is data-only perf metadata: no C functions, structs, classes, or executable statements are defined here.

The requested range starts inside the preceding `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN` object, showing only its trailing `UMask` and `Unit` fields. The complete objects visible in this range define M2PCIe vertical ring "in use" occupancy events for AD, AKC, AK, BL, IV, and TGC rings, and the chunk ends with the top-level JSON array close.

## APIs And Data Defined

- The public surface is a list of JSON event descriptors consumed by perf's PMU events generator, not callable code.
- Each complete descriptor exposes perf event metadata fields: `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.
- All complete descriptors in this chunk use `Counter: "0,1,2,3"`, `Experimental: "1"`, `PerPkg: "1"`, and `Unit: "M2PCIe"`.
- `UNC_M2P_VERT_RING_AD_IN_USE.*` uses event code `0xb0`. The complete visible variants are `DN_ODD` with `UMask 0x8`, `UP_EVEN` with `UMask 0x1`, and `UP_ODD` with `UMask 0x2`; the visible boundary lines also show the tail of the missing `DN_EVEN` variant with `UMask 0x4`.
- `UNC_M2P_VERT_RING_AKC_IN_USE.*` uses event code `0xb4` with four direction/parity variants: `DN_EVEN` `0x4`, `DN_ODD` `0x8`, `UP_EVEN` `0x1`, and `UP_ODD` `0x2`.
- `UNC_M2P_VERT_RING_AK_IN_USE.*` uses event code `0xb1` with the same four direction/parity umasks: `DN_EVEN` `0x4`, `DN_ODD` `0x8`, `UP_EVEN` `0x1`, and `UP_ODD` `0x2`.
- `UNC_M2P_VERT_RING_BL_IN_USE.*` uses event code `0xb2` with the same four direction/parity umasks.
- `UNC_M2P_VERT_RING_IV_IN_USE.*` uses event code `0xb3`, but only has direction variants in this chunk: `DN` `0x4` and `UP` `0x1`. Its description says there is only one IV ring and discusses monitoring even/odd rings by selecting paired events, but this file's IV event names do not expose `_EVEN` or `_ODD` suffixes in this visible range.
- `UNC_M2P_VERT_RING_TGC_IN_USE.*` uses event code `0xb5` with the same four direction/parity umasks as AD/AKC/AK/BL.

## Control Flow

There is no runtime control flow in the JSON file itself. The implied build and runtime flow is:

1. The perf build includes `tools/perf/pmu-events/arch/x86/icelakex/uncore-io.json` as part of the x86 PMU event database.
2. `tools/perf/pmu-events/jevents.py` parses the JSON descriptors and generates `pmu-events.c` tables.
3. perf links the generated PMU event tables into its event lookup support.
4. Commands such as `perf list` and `perf stat -e <EventName>` can expose or select these Ice Lake Xeon M2PCIe uncore events when the CPU model and PMU unit mapping match.

For the hardware measurement semantics described here, each event counts cycles where the named vertical ring is in use at a ring stop. Passing packets and sunk packets count; packets sent from the ring stop do not count. Direction semantics are topology-sensitive: on one side of the ring `UP` maps to the clockwise ring and `DN` to the counter-clockwise ring, while the other side reverses this mapping.

## State And Data Effects

- This chunk has no mutable program state and performs no reads or writes.
- The generated perf metadata state includes event names, raw event codes, umasks, eligible counters, unit names, package scoping, and descriptions.
- At runtime, consumers configure uncore M2PCIe PMU counters using `EventCode` plus `UMask`; the counters then accumulate hardware cycles for selected vertical ring occupancy conditions.
- `PerPkg: "1"` indicates package-scoped measurement metadata, so consumers should treat the event as package-level uncore state rather than per-core state.
- The event groups encode a stable mapping where `UP_EVEN` is `0x1`, `UP_ODD` is `0x2`, `DN_EVEN` is `0x4`, and `DN_ODD` is `0x8` for the four-variant ring families.

## Dependencies

- The file belongs to the Linux perf PMU event database under `tools/perf/pmu-events/arch/x86/icelakex`.
- `tools/perf/pmu-events/jevents.py` and the perf build rules in `tools/perf/pmu-events/Build` are responsible for parsing this JSON and emitting generated C tables.
- `tools/perf/pmu-events/README` documents that JSON files under `pmu-events/arch/<arch>` are converted into `pmu-events.c` and then linked into perf.
- CPU/model selection depends on the surrounding x86 mapfile and the `icelakex` event directory, outside this chunk.
- Runtime interpretation depends on perf's PMU lookup and uncore event encoding logic, plus the kernel-exposed M2PCIe uncore PMU instances.
- The hardware contract behind these descriptors is the Ice Lake Xeon uncore I/O/M2PCIe PMU. The JSON names and codes are not self-validating without the processor uncore event specification.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong `EventCode` or `UMask` would still parse as valid JSON but would program a different hardware event.
- The chunk starts in the middle of a JSON object, so line-range-local tools cannot parse this slice alone as standalone JSON. Whole-file parsers must include preceding lines to see the complete `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN` descriptor.
- Event naming, event code, and umask suffixes must stay aligned. For example, `DN_ODD` should remain paired with `UMask 0x8`; swapping suffixes while leaving valid hex values would silently mislabel measurements.
- Similar descriptions contain copy/paste artifacts such as "JKT" in AKC/TGC descriptions, "We really have two rings in --" in AK descriptions, missing spaces after `ring stop.`, and double spaces in some BL descriptions. These are documentation-quality risks, but changing them may alter generated user-visible perf descriptions.
- The IV description references `UP_EVEN`, `DN_EVEN`, `UP_ODD`, and `DN_ODD` selection even though the visible IV descriptors are only `UP` and `DN`; this may be inherited text or may rely on events outside the visible range/specification.
- All events are marked `Experimental`; scripts or users may filter, display, or treat them differently from stable events.
- The final line closes the top-level array. Any added object before this close must preserve comma placement and valid JSON formatting.

## Unresolved Cross-Chunk References

- The full `UNC_M2P_VERT_RING_AD_IN_USE.DN_EVEN` object begins before line 10854; this chunk only shows its `UMask` and `Unit` tail.
- Earlier chunks define preceding M2PCIe events, including the event families that lead into the vertical ring occupancy block.
- The x86 model map that selects the `icelakex` directory is outside this chunk.
- The generated `pmu-events.c` output is not present in this source chunk and is normally produced during the perf build.
- Kernel and perf runtime code that maps `Unit: "M2PCIe"` to actual uncore PMU devices is outside this JSON file.
- The authoritative Intel uncore PMU documentation needed to verify the copy/paste text and IV parity wording is not visible in this chunk.

