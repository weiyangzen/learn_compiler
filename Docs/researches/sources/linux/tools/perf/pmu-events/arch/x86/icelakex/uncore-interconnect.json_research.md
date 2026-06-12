# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_596b22ff5466_0001: lines 1-6627
- chunk_e893fc770db7_0002: lines 6628-11745
- chunk_7264791fe93f_0003: lines 11746-16799
- chunk_4bd43a263fbe_0004: lines 16800-17915

## Synthesized Findings

### chunk_596b22ff5466_0001 lines 1-6627

# Chunk Research: chunk_596b22ff5466_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`
Line range: 1-6627

## Scope

This chunk is the opening slice of the Ice Lake Xeon uncore interconnect PMU event JSON used by Linux `perf`. It starts the top-level JSON array and contains data records for symbolic uncore events, not executable code.

The visible range defines 643 complete event records and then starts one additional record at the boundary. The complete records cover the IRP unit first, then a large part of the M2M unit. The chunk begins with `UNC_I_CACHE_TOTAL_OCCUPANCY.ANY` and the first IRP clock/coherency/FIFO/transaction groups, switches to M2M at `UNC_M2M_AG0_AD_CRD_ACQUIRED0.TGR0`, and ends after line 6627 with only the `EventCode` field of the next `UNC_M2M_TxR_HORZ_NACK.BL_UNCRD` record visible.

This range is not standalone valid JSON because the top-level array continues beyond the chunk and the final visible object is incomplete.

## APIs And Data Defined

- The public surface is perf PMU event metadata keyed mainly by `EventName`. Users and perf internals consume these names as aliases for raw event encodings.
- Each complete record names an event and supplies some subset of `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.
- The chunk has 643 complete `EventName` entries. Of those complete records, 73 have `Unit: "IRP"` and 570 have `Unit: "M2M"`.
- Counter constraints are regular by unit: IRP events use counters `0,1`; M2M events use counters `0,1,2,3`. The partial boundary record also shows `Counter: "0,1,2,3"`.
- All complete records are package-scoped through `PerPkg: "1"`.
- 620 complete records are marked `Experimental: "1"`, so most visible M2M and IRP events are exposed as experimental metadata.
- 549 complete records carry a `UMask`; events without `UMask` rely on the base `EventCode` alone.
- 309 complete records carry `PublicDescription`. Others expose only a brief description or, in a few generated-looking cases, no brief description in the visible line range.
- This chunk does not define metrics: no `MetricName`, `MetricExpr`, `ScaleUnit`, `SampleAfterValue`, `EdgeDetect`, `Invert`, `AnyThread`, or related metric/event modifier fields appear in lines 1-6627.

Major visible event families include:

- IRP cache and coherency events: `UNC_I_CACHE_TOTAL_OCCUPANCY`, `UNC_I_CLOCKTICKS`, `UNC_I_COHERENT_OPS`, `UNC_I_IRP_ALL`, `UNC_I_MISC0`, and `UNC_I_MISC1`.
- IRP queue and transaction events: FAF, P2P, snoop response, inbound/outbound transactions, TxC queue inserts/occupancy/full cycles, TxR2 credit stalls, and TxS data/request occupancy.
- M2M agent credit events: `UNC_M2M_AG0_*` and `UNC_M2M_AG1_*` AD/BL credit acquired and occupancy groups, split across transgressor masks such as `TGR0` through `TGR10`.
- M2M direct routing and directory events: direct-to-core/direct-to-UPI overrides or not-taken reasons, directory hit/lookup/miss/update, tag hit/miss, tracker inserts/full/not-empty/occupancy.
- M2M memory traffic events: `UNC_M2M_IMC_READS` and `UNC_M2M_IMC_WRITES`, including aggregate, channel-specific, normal/isochronous, DDR-as-cache, DDR-as-memory, PMM, and TGR variants.
- M2M prefetch CAM events: inserts, occupancy, cycles full/not-empty, deallocs, demand drops, merge/no-merge, response miss, RxC activity, and per-channel drop reasons.
- M2M ring, RxC/RxR, scoreboard, and stall events: ring bounce/starvation/throttle counters, receive queue inserts/occupancy/bypass/credit-starved/busy-starved groups, scoreboard accepts/rejects, and horizontal credit stall groups.
- M2M TxC and horizontal TxR egress events: AD/AK/AKC/BL credit, cycles, inserts, occupancy, no-credit stalls, horizontal ADS used, bypass, cycles full/not-empty, inserts, and the beginning of horizontal NACK records.

## Control Flow

There is no runtime control flow inside this chunk. It is declarative JSON data.

The consuming flow is:

1. `tools/perf/pmu-events/jevents.py` reads architecture PMU JSON files while building `pmu-events.c`.
2. For each JSON object, `EventCode` is parsed as the base `event=...` value, and nonzero fields such as `UMask` are appended to the perf event string as `umask=...`.
3. `EventName` is lowercased for the generated event name, descriptions are carried into the generated table, and `Unit` is converted into a Linux PMU name. Units not in the special mapping table become `uncore_<unit.lower()>`, so the visible `IRP` and `M2M` units map by default to `uncore_irp` and `uncore_m2m`.
4. The generated `pmu-events.c` is compiled into perf. At runtime, perf selects the `icelakex` table using `arch/x86/mapfile.csv` and exposes the events through commands such as `perf list` and `perf stat -e <event>`.

This chunk therefore affects control flow indirectly: bad metadata can make perf generate the wrong event alias, target the wrong uncore PMU, use an invalid counter set, or encode the wrong event/umask pair.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes.
- The generated perf tables derived from this data become static event metadata in the perf binary.
- Runtime state affected by consumers is hardware PMU programming for Ice Lake Xeon uncore interconnect units.
- IRP events observe I/O coherency tracker state: outstanding inbound read/write occupancy, coherent operations, FAF/P2P queues, snoop responses, inbound/outbound inserts, and TxC/TxS/TxR pressure.
- M2M events observe common mesh stop and memory-side interconnect state: agent credits, directory outcomes, IMC read/write classification, PMM/distress behavior, prefetch CAM activity, receive/transmit queue pressure, ring traffic, scoreboard behavior, and horizontal egress NACKs.
- `PerPkg: "1"` means these events are intended for package-level aggregation rather than per-core counting.
- `Counter` restricts which hardware counters can legally count a given event. Violating these constraints in generated aliases or user selection can produce invalid or misleading perf configurations.

## Dependencies

- `sources/linux/tools/perf/pmu-events/README` describes the data contract: JSON topic files are consumed by `jevents` to generate `pmu-events.c`, which is then compiled into perf.
- `sources/linux/tools/perf/pmu-events/jevents.py` is the direct parser/generator for fields visible here, including `EventName`, `BriefDescription`, `PublicDescription`, `Unit`, `PerPkg`, `EventCode`, and `UMask`.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps CPUID pattern `GenuineIntel-6-6[AC]` to the `icelakex` PMU event directory, so this file participates in the Ice Lake Xeon event table.
- Perf display paths such as `sources/linux/tools/perf/builtin-list.c` can emit these generated event fields for `perf list` style output.
- Correctness depends on the Linux uncore PMU drivers exposing PMU names and event encodings compatible with this JSON, especially the default `uncore_irp` and `uncore_m2m` names inferred from `Unit`.
- The rest of `uncore-interconnect.json` is part of the same JSON array and must be considered for full-file validity and full event-family coverage.

## Risks And Invariants

- The primary invariant is exact event encoding fidelity. `EventCode` plus optional `UMask` must match the hardware event contract for Ice Lake Xeon uncore units.
- `EventCode` casing varies, for example `0x0F` and `0x0f`. `jevents.py` parses both numerically, so normalization is safe for generated encodings, but textual checks should not treat casing differences as distinct event codes.
- Several groups intentionally share an `EventCode` and differ only by `UMask`. Duplicate event codes are expected and must not be deduplicated without preserving masks and names.
- Aggregate masks such as `ALL`, `ALLCH`, `AD_ALL`, and `BL_ALL` combine component masks. Validators should allow masks like `0x11` or `0x44` to represent credited plus uncredited subchannels.
- Some generated descriptions are sparse or repetitive, and many entries lack `PublicDescription`. Consumers must tolerate missing long descriptions.
- `Experimental: "1"` is common in this chunk. UI or scripting consumers may filter experimental events, so changing this flag can materially change event visibility.
- `Unit` controls PMU-name generation. A typo in `IRP` or `M2M` would likely generate a different `uncore_*` PMU name and make aliases unusable on real systems.
- The chunk boundary splits a JSON object. Counting fields naively across lines 1-6627 gives one extra `Counter`/`EventCode` without a matching visible `EventName`, which is a chunking artifact rather than necessarily a source-file defect.
- Because this is data consumed at build time, syntax errors anywhere in the full JSON file can break perf's generated PMU event table even though this chunk has no executable code.

## Unresolved Cross-Chunk References

- The record beginning at lines 6624-6627 is incomplete in this chunk. Its visible fields describe `CMS Horizontal Egress NACKs : BL - Uncredited`, but its `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, `Unit`, closing brace, and comma are outside the requested range.
- The rest of `UNC_M2M_TxR_HORZ_NACK` continues after this chunk, including at least the missing `BL_UNCRD` fields and likely the `IV` variant visible in the following lines of the full file.
- Later portions of `uncore-interconnect.json` contain additional M2M and other uncore interconnect families needed for a complete per-file report.
- The full JSON array closing bracket is outside this chunk, so full-file parse validity cannot be established from this slice alone.
- Hardware-level definitions for the uncore IRP and M2M PMUs are outside this JSON file; this chunk documents the perf metadata but cannot prove the kernel PMU driver accepts every visible encoding.


### chunk_e893fc770db7_0002 lines 6628-11745

# Chunk Research: chunk_e893fc770db7_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`
Line range: 6628-11745

## Scope

This chunk is a middle slice of the Ice Lake Xeon uncore interconnect PMU event JSON table used by Linux `perf`. It is declarative data, not executable code. The visible range contains PMU event descriptors for two uncore units:

- `M2M`: Common Mesh Stop / memory-to-mesh related egress, vertical ring, WPQ, and write-tracker events.
- `M3UPI`: UPI-facing mesh/interconnect events, including credit, ring, arbitration, flit generation, ingress insert, and ingress occupancy events.

The requested line range starts inside an `UNC_M2M_TxR_HORZ_NACK.BL_UNCRD` JSON object and ends inside an `UNC_M3UPI_RxC_OCCUPANCY_VN1.AD_RSP` JSON object. Within the strict range, there are 470 complete JSON event objects plus the visible portions of those two boundary objects. Counting full objects that overlap the range gives 472 event descriptors.

## APIs And Data Surface

The exported surface is the perf PMU event schema consumed by the `pmu-events` tooling and exposed to users through generated perf event tables. Each event object describes one named metric selector with fields such as:

- `EventName`: public perf event name, e.g. `UNC_M2M_TxR_HORZ_OCCUPANCY.AD_ALL` or `UNC_M3UPI_RxC_INSERTS_VN0.BL_WB`.
- `EventCode`: hardware event selector value.
- `UMask`: unit mask selecting a sub-event, traffic class, channel, target, direction, ring, virtual network, or message type.
- `Counter`: programmable counter indexes that can count the event.
- `Unit`: uncore PMU unit name, here `M2M` or `M3UPI`.
- `BriefDescription` and `PublicDescription`: user-facing descriptions used by perf list/help output.
- `PerPkg`: package-scoped event marker.
- `Experimental`: marks these events as experimental.

The `M2M` event families visible in this chunk cover:

- Horizontal CMS egress NACK, occupancy, and injection starvation events: `UNC_M2M_TxR_HORZ_NACK`, `UNC_M2M_TxR_HORZ_OCCUPANCY`, `UNC_M2M_TxR_HORZ_STARVED`.
- Vertical CMS anti-deadlock slot, bypass, full/not-empty cycles, inserts, NACK, occupancy, and starvation events, split across regular ring classes and `AKC`/`TGC` extension selectors: `UNC_M2M_TxR_VERT_*`.
- Vertical ring in-use events by ring and direction: `UNC_M2M_VERT_RING_AD_IN_USE`, `AK_IN_USE`, `AKC_IN_USE`, `BL_IN_USE`, `IV_IN_USE`, and `TGC_IN_USE`.
- Write pending queue and write tracker events: `UNC_M2M_WPQ_FLUSH`, `WPQ_NO_REG_CRD`, `WPQ_NO_REG_CRD_PMM`, `WPQ_NO_SPEC_CRD`, `WR_TRACKER_FULL`, `WR_TRACKER_INSERTS`, `WR_TRACKER_NE`, `WR_TRACKER_OCCUPANCY`, and posted/nonposted tracker inserts/occupancy.

The `M3UPI` event families visible in this chunk cover:

- Agent 0/1 AD and BL credit acquired/occupancy events for target groups `TGR0` through `TGR10`.
- Clock, CMS clock, die-to-core/die-to-UPI sent, distress, egress ordering, horizontal ring in-use, CHA/M2 credit-empty, external miscellaneous, multi-slot receive, ring bounce, sink starvation, and source throttle events.
- Receive-control arbitration events for VN0/VN1: arbitration lost, no credit, no request, and miscellaneous arbitration windows/programming states.
- Receive-control credit/flit pipeline events: bypassed, credit miscellaneous, credit occupancy, not-empty cycles, data flits not sent, BL flit generation/slotting, header flit generation, header flits sent/not sent, and held-message events.
- VN0/VN1 ingress queue insert and occupancy events by AD message class (`REQ`, `RSP`, `SNP`) and BL message class (`NCB`, `NCS`, `RSP`, `WB`).

Most events use counters `0,1,2,3`; `UNC_M3UPI_RxC_BYPASSED` and `UNC_M3UPI_RxC_HELD` are visible with counters `0,1,2`.

## Control Flow

There is no runtime control flow in this chunk. The file is a JSON array of event objects. The only ordering is the table order used by the perf event-generation pipeline:

1. Completion of horizontal `M2M` CMS egress events from the previous chunk.
2. `M2M` vertical CMS egress and vertical ring usage events.
3. `M2M` WPQ/write-tracker events.
4. Transition to `M3UPI` credit, clock, ring, distress, and receive-control events.
5. Beginning of VN1 receive-control occupancy events, which continues beyond this chunk.

At build time, Linux perf tooling parses this JSON data into generated PMU event tables. At runtime, perf users select an `EventName`; perf maps the descriptor to the event code/unit mask/counter constraints for the relevant uncore PMU.

## State And Data Model

The chunk models hardware counting state indirectly. It does not allocate, mutate, or own software state. Its data describes which hardware transactions or cycles can be counted by Ice Lake Xeon uncore PMU boxes.

The visible `M2M` state domains include:

- CMS transgress-buffer behavior for packets entering horizontal or vertical mesh rings.
- Ring classes `AD`, `AK`, `AKC`, `BL`, `IV`, and `TGC`, with credited/uncredited variants where available.
- Agent-specific vertical egress traffic for agent 0 and agent 1.
- Ring direction and lane selection such as up/down, even/odd, left/right.
- Memory-side write pressure through WPQ and write tracker fullness, occupancy, inserts, and credit starvation.

The visible `M3UPI` state domains include:

- UPI agent credit acquisition and occupancy for AD/BL rings and target groups.
- Mesh and horizontal ring utilization, bounce, distress, ordering, and starvation indicators.
- Receive-control arbitration outcomes for virtual networks VN0 and VN1.
- Header/data flit generation, slotting, hold, and backpressure conditions.
- Ingress queue inserts and occupancy used with companion not-empty or allocation events to derive average occupancy or queuing latency.

All visible event objects are marked `Experimental: "1"` and `PerPkg: "1"`, so downstream users should treat the event names and descriptions as package-scope experimental PMU metadata rather than stable kernel ABI constants.

## Dependencies

This chunk depends on the surrounding JSON file for array structure and complete boundary objects. The opening `[` and closing `]` are outside this range, and the first/last visible objects are split across adjacent chunks.

External dependencies are data-consumer dependencies rather than code calls:

- Linux `tools/perf/pmu-events` JSON schema and generation scripts.
- perf uncore PMU support that understands `Unit`, `EventCode`, `UMask`, counter masks, package scope, and experimental flags.
- Ice Lake Xeon uncore hardware definitions for `M2M` and `M3UPI` units.
- The rest of the same `uncore-interconnect.json` file for adjacent event families and for complete VN1 occupancy coverage.

There are no local includes, functions, classes, imports, macros, or direct symbol references in this chunk.

## Risks And Review Notes

- Boundary incompleteness matters. The line range starts after the `BriefDescription`, `Counter`, and `EventCode` fields of `UNC_M2M_TxR_HORZ_NACK.BL_UNCRD`, and ends before the `UMask` and `Unit` fields of `UNC_M3UPI_RxC_OCCUPANCY_VN1.AD_RSP`.
- Event selector data is hardware-sensitive. A wrong `EventCode` or `UMask` would make perf program the wrong uncore event, producing misleading performance data rather than an obvious build failure.
- Repeated families are mechanically patterned across agents, target groups, virtual networks, rings, channels, and traffic classes. This makes drift easy to miss: a single swapped suffix, mask, or description can look plausible.
- Some descriptions contain copy/paste inconsistencies visible in this range, such as VN0 occupancy text referring to "UPI VN1 Ingress" semantics. These may be inherited from vendor event data, but they are user-visible through perf descriptions.
- All events in this chunk are experimental. Consumers should avoid assuming long-term naming or semantic stability without checking the source event tables for their target kernel version.
- Counter constraints differ for a few `M3UPI_RxC_*` families. Code or documentation that assumes every event here is countable on counters `0,1,2,3` will be wrong for families constrained to `0,1,2`.

## Unresolved Cross-Chunk References

- Previous chunk: completes the beginning of `UNC_M2M_TxR_HORZ_NACK.BL_UNCRD` and earlier horizontal NACK variants, including fields not visible in this range.
- Next chunk: completes `UNC_M3UPI_RxC_OCCUPANCY_VN1.AD_RSP` and continues the VN1 occupancy variants such as `AD_SNP`, `BL_NCB`, `BL_NCS`, `BL_RSP`, and `BL_WB`.
- Earlier and later chunks of the same file are needed to understand the full uncore interconnect event catalog and whether related not-empty/allocation companion events exist for every occupancy family.
- Build-time generation behavior is outside this chunk; the exact parser, generated C tables, and runtime perf lookup paths must be inspected under `tools/perf/pmu-events` and related perf code.


### chunk_7264791fe93f_0003 lines 11746-16799

# Chunk Research: chunk_7264791fe93f_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`
Line range: `11746-16799`

## Scope

This chunk is a JSON data slice from the Ice Lake Xeon uncore interconnect PMU event table used by Linux `perf` PMU event tooling. It is not executable code; its "APIs" are the event records and fields consumed by perf's pmu-events parser and exposed to users as symbolic event names.

The requested range starts and ends inside event objects:

- Lines 11746-11748 are the tail of `UNC_M3UPI_RxC_OCCUPANCY_VN1.AD_RSP`, whose `BriefDescription`, `Counter`, `EventCode`, `EventName`, and `PublicDescription` begin before this chunk.
- Lines 16793-16799 begin `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC`; its `UMask`, `Unit`, and closing brace continue after this chunk at lines 16800-16802.

## API Surface

Each visible record follows the perf PMU event schema:

- `EventName`: symbolic perf event name, usually a base event plus a dot-qualified filter such as `.AD_SNP`, `.VN0_REQ`, `.TGR7`, or `.WB_OPC`.
- `EventCode`: hardware event select value, often shared by a family while `UMask` distinguishes subevents.
- `UMask`: unit mask selecting message class, slot, direction, credit type, virtual network, or traffic class. Some single events omit `UMask`.
- `Counter`: generally `"0,1,2,3"` for most `M3UPI` and `UPI` events; a few RxC packing events use `"0,1,2"`.
- `Unit`: mostly `M3UPI`, switching to `UPI` at `UNC_UPI_CLOCKTICKS` around line 16293.
- `PerPkg`: `"1"` marks package-scoped counting.
- `Experimental`: `"1"` marks all visible records as experimental.
- `BriefDescription` and optional `PublicDescription`: user-facing metadata shown by perf tooling.

Major visible event families:

- `UNC_M3UPI_RxC_*`: VN1 occupancy, VN0/VN1 packing misses, remote VNA credit levels, and VNA credit allocation choices.
- `UNC_M3UPI_RxR_*`: transgress ingress busy/credit starvation, bypass, inserts, and occupancy over AD/BL/AK/AKC/IV filters.
- `UNC_M3UPI_STALL*_NO_TxR_HORZ_CRD_*`: horizontal transgress credit stalls for AD/BL, agent 0/1, and transgress ids.
- `UNC_M3UPI_TxC_*`: CMS transmit-side AD/BL arbitration failures, flit queue bypass, non-empty cycles, inserts, occupancy, and BL writeback queue occupancy.
- `UNC_M3UPI_TxR_HORZ_*` and `UNC_M3UPI_TxR_VERT_*`: ring ADS usage, bypass, full/non-empty cycles, inserts, NACKs, occupancy, and starvation for horizontal and vertical rings.
- `UNC_M3UPI_UPI_PEER_*`: peer AD/BL credit-empty conditions by VN and message type.
- `UNC_M3UPI_VERT_RING_*`: vertical ring in-use state for AD, AK, AKC, BL, IV, and TGC, split by up/down and even/odd where applicable.
- `UNC_M3UPI_VN{0,1}_CREDITS_USED` and `UNC_M3UPI_VN{0,1}_NO_CREDITS`: VN credit consumption and no-credit cycles across REQ/RSP/SNP/WB/NCB/NCS-style filters.
- `UNC_M3UPI_WB_OCC_COMPARE` and `UNC_M3UPI_WB_PENDING`: writeback occupancy comparison and pending-state filters for local destination, route-through, combined local/route-through, and waiting-for-pull states.
- `UNC_M3UPI_XPT_PFTCH`: prefetch arrival, arbitration, bypass, flitting, and loss reasons.
- `UNC_UPI_*`: UPI link clock ticks, direct attempts, flow queue VNA credit states, L0/L0p/L1/power/init cycles, M3 bypass/RxQ block reasons, M3 credit return block, request slot2 classes, and Rx link basic header match filters.

## Control Flow

There is no procedural control flow in this chunk. Runtime behavior is data-driven:

1. Linux perf's PMU event build/generation path reads this JSON table.
2. The table entries become named event aliases for the Ice Lake Xeon uncore interconnect PMUs.
3. At measurement time, `EventCode` and `UMask` are programmed into the appropriate uncore PMU unit (`M3UPI` or `UPI`).
4. Users choose filters through `EventName` aliases rather than constructing raw event select and mask values manually.

Within each family, the control relationship is encoded structurally: a shared `EventCode` provides the base counter source and per-entry `UMask` selects a subcondition. For example, `UNC_UPI_RxL_BASIC_HDR_MATCH.*` uses `EventCode` `0x05` and masks to choose message class/opcode matching variants.

## State And Semantics

The chunk describes hardware-observed state rather than software state:

- Queue state: occupancy, non-empty cycles, inserts, bypasses, full cycles, no-credit stalls, and packing misses.
- Credit state: remote VNA levels, VNA allocation constraints, VN0/VN1 credit use, peer AD/BL credit-empty states, and credit return blocking.
- Ring state: horizontal and vertical ring occupancy, ADS usage, starvation, NACK, bypass, and in-use directions.
- Link state: UPI clock ticks, L0/L0p/L1 power cycles, PHY init cycles, L1 request/ack/nack activity, and Rx link header matching.
- Message class filters: AD/BL/AK/AKC/IV/TGC rings and REQ/RSP/SNP/WB/NCB/NCS traffic classes appear repeatedly as masks.

Most `M3UPI` entries are package-scoped and experimental, so any consumer should preserve `PerPkg` and `Experimental` metadata when generating documentation or perf alias files.

## Dependencies

This chunk depends on the surrounding JSON array remaining syntactically valid across chunk boundaries. Since both the first and last records are partial from the requested perspective, validation of this chunk alone is not meaningful; validation must use the complete source file or adjacent chunks.

External consumers are Linux perf's pmu-events generation/parsing code and any tests or documentation that expect the standard event fields. The event aliases also depend on Intel uncore PMU semantics for Ice Lake Xeon M3UPI and UPI units; the JSON does not define the hardware behavior itself.

The `PublicDescription` text references related metrics and events outside this slice, including VN ingress not-empty/allocation events, UPI flits transferred, and other RxL/TxL event families that continue after line 16799.

## Risks

- Boundary-fragment risk: line 11746 starts after an object has already begun, and line 16799 cuts off before `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC` is complete. A per-chunk parser would report invalid JSON unless it reattaches adjacent lines.
- Repetition risk: many families differ only by `UMask`, suffix, and description text. Mechanical generation or review errors can silently swap descriptions, suffixes, or masks.
- Description/name mismatch risk: the VN credit families around lines 15749-16008 show suspicious mismatches. For example, `BriefDescription` says `WB on BL` while `EventName` is `.NCB`, and later `RSP on BL` while `EventName` is `.WB`. The `UMask` and message-class prose appear to follow the description, so downstream consumers relying on the suffix may misinterpret these aliases.
- Legacy terminology risk: at least the VN1 credit descriptions mention QPI even though this file is UPI-oriented, suggesting copied text that may be semantically stale.
- Experimental-event risk: all visible records are marked `"Experimental": "1"`, so event availability, naming, or semantics may be less stable than non-experimental perf aliases.
- Counter-set risk: most entries allow counters `0,1,2,3`, but RxC packing miss entries use `0,1,2`; tools that assume every event in this file supports all four counters would be wrong.
- Mask-composition risk: aggregate aliases such as `AD_ALL` and `BL_ALL` combine credited and uncredited masks, while narrower aliases use individual bits. Documentation or tooling must avoid treating all suffixes as mutually exclusive single-bit masks.

## Unresolved Cross-Chunk References

- The complete `UNC_M3UPI_RxC_OCCUPANCY_VN1.AD_RSP` record begins before line 11746.
- The complete `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC` record ends after line 16799.
- The `UNC_UPI_RxL_BYPASSED.*`, RxL flit/insert/occupancy, TxL, and remaining UPI link-layer families begin immediately after this chunk and are needed for a full UPI receive/transmit link-layer picture.
- Earlier chunks likely contain the beginning of the RxC occupancy family, including VN0 and the first VN1 variants, plus related not-empty/allocation events referenced by the descriptions.
- Later chunks are needed to determine whether the VN credit description/name mismatch is repeated, corrected, or explained elsewhere in the same source file.


### chunk_4bd43a263fbe_0004 lines 16800-17915

# Chunk Research: chunk_4bd43a263fbe_0004

Source: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-interconnect.json`, lines 16800-17915.

## Scope

This chunk is the final segment of a Linux `perf` PMU event JSON table for Ice Lake Xeon uncore interconnect events. It is declarative metadata, not executable code. Each object describes one event or umask variant that the perf PMU event tooling can expose by `EventName`, `EventCode`, optional `UMask`, `Counter`, `Unit`, and flags such as `PerPkg` and `Experimental`.

The line range starts inside the tail of the preceding `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC` object: only its `UMask` and `Unit` fields plus closing brace are visible at lines 16800-16802. The rest of the chunk contains complete event objects and closes the top-level JSON array at line 17915.

## APIs and Data Surface

The effective API is the PMU event-name namespace consumed by perf tooling:

- `UNC_UPI_RxL_BYPASSED.SLOT0` through `.SLOT2` use `EventCode` `0x31`, `Counter` `0,1,2,3`, `Unit` `UPI`, and slot `UMask` values `0x1`, `0x2`, `0x4`. They count receive flits that bypass the RxQ flit buffer.
- `UNC_UPI_RxL_CRC_ERRORS` (`0x0B`) and `UNC_UPI_RxL_CRC_LLR_REQ_TRANSMIT` (`0x08`) describe link CRC errors and LLR retry requests.
- `UNC_UPI_RxL_CREDITS_CONSUMED_VN0`, `VN1`, and `VNA` use codes `0x39`, `0x3A`, and `0x38` to count RxQ credit consumption by virtual network.
- `UNC_UPI_RxL_FLITS.*` use `EventCode` `0x03` with masks for received flit classes and slots: `ALL_DATA`, `ALL_NULL`, `DATA`, `IDLE`, `LLCRD`, `LLCTRL`, `NON_DATA`, `NULL`, `PROTHDR`, and `SLOT0` to `SLOT2`.
- `UNC_UPI_RxL_INSERTS.SLOT0` through `.SLOT2` use `EventCode` `0x30` and slot masks for RxQ flit buffer allocations.
- `UNC_UPI_RxL_OCCUPANCY.SLOT0` through `.SLOT2` use `EventCode` `0x32` and slot masks for cycle-accumulated RxQ occupancy.
- `UNC_UPI_RxL_SLOT_BYPASS.*` uses `EventCode` `0x33` and masks for source slot to alternate RxQ routing combinations, but has only terse generated descriptions.
- `UNC_UPI_TxL0P_CLK_ACTIVE.*`, `UNC_UPI_TxL0P_POWER_CYCLES`, `UNC_UPI_TxL0P_POWER_CYCLES_LL_ENTER`, `UNC_UPI_TxL0P_POWER_CYCLES_M3_EXIT`, and `UNC_UPI_TxL0_POWER_CYCLES` describe UPI transmit-link clock-active and power-state cycles.
- `UNC_UPI_TxL_BASIC_HDR_MATCH.*` uses `EventCode` `0x04` for transmit-side header class matching, mirroring the receive-side family from earlier chunks. Variants include `NCB`, `NCS`, `REQ`, `RSPCNFLT`, `RSPI`, `RSP_DATA`, `RSP_NODATA`, `SNP`, and `WB`, with `_OPC` variants where opcode matching is enabled.
- `UNC_UPI_TxL_BYPASSED`, `UNC_UPI_TxL_FLITS.*`, `UNC_UPI_TxL_INSERTS`, and `UNC_UPI_TxL_OCCUPANCY` expose transmit-side buffer bypass, flit class, allocation, and occupancy counters.
- `UNC_UPI_VNA_CREDIT_RETURN_BLOCKED_VN01` and `UNC_UPI_VNA_CREDIT_RETURN_OCCUPANCY` describe VNA credit-return behavior on the UPI link.
- The chunk then switches from `Unit` `UPI` to `Unit` `UBOX`: `UNC_U_CLOCKTICKS`, `UNC_U_EVENT_MSG.*`, `UNC_U_LOCK_CYCLES`, `UNC_U_M2U_MISC1.*`, `UNC_U_M2U_MISC2.*`, `UNC_U_M2U_MISC3.*`, `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`, `UNC_U_RACU_DRNG.*`, and `UNC_U_RACU_REQUESTS`.

Most entries are marked `"PerPkg": "1"`, meaning the event is package scoped. Most detailed UPI and UBOX events in this range are also marked `"Experimental": "1"`, while rollup flit events such as `ALL_DATA`, `ALL_NULL`, `NON_DATA`, `UNC_UPI_TxL0P_POWER_CYCLES`, `UNC_UPI_TxL0_POWER_CYCLES`, and `UNC_U_CLOCKTICKS` are not uniformly experimental.

## Control Flow

There is no runtime control flow in this file. Perf's generated event tables or JSON reader will process the top-level array sequentially and register each object as an event definition. The ordering is still meaningful for maintainers: the chunk groups UPI receive events first, then UPI transmit/power events, then UBOX events, ending the file.

Where a family shares an `EventCode`, the control behavior is deferred to PMU encoding: users select an event name, and perf programs the shared event code plus the variant `UMask`. Examples include `UNC_UPI_RxL_FLITS.*` (`0x03`), `UNC_UPI_TxL_FLITS.*` (`0x02`), and `UNC_U_EVENT_MSG.*` (`0x42`).

## State and Semantics

The state represented here is hardware counter selection state:

- `Counter` constrains which programmable counters may count the event. UPI events in this chunk generally allow counters `0,1,2,3`; UBOX events generally allow `0,1`; `UNC_U_CLOCKTICKS` uses the dedicated `FIXED` counter.
- `EventCode` and `UMask` encode the hardware selector. Missing `UMask` indicates the event uses only its base event code or has no listed mask in this JSON.
- `Unit` selects the uncore PMU block (`UPI` or `UBOX`) that owns the event.
- `PerPkg` indicates package-level aggregation.
- `Experimental` signals events whose interface or interpretation may be less stable.

The public descriptions describe hardware queues and link-layer state rather than software state. Several events are intended to be used together for derived metrics: RxQ inserts with RxQ occupancy to estimate lifetime, RxQ occupancy with not-empty cycles to estimate average occupancy, and Tx inserts/occupancy with cycles-not-empty or allocation counts for TxQ residency.

## Dependencies

This chunk depends on the surrounding JSON array structure and on perf's pmu-events schema accepting the fields used here. It also depends on architectural definitions for Ice Lake Xeon UPI and UBOX PMU encodings: event codes, umask meanings, counter availability, package scope, and names such as L0, L0p, L0c, LLR, LLCRD, LLCTRL, VN0/VN1/VNA, BGF, RxQ, TxQ, IDI, RACU, and M2U.

The `UNC_UPI_TxL_BASIC_HDR_MATCH.*` and visible tail of `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC` depend on the bitfield convention described in their `PublicDescription`: message class, message class enable, opcode, opcode enable, local/remote enables, data and non-data header enables, dual-slot header enable, and single-slot header enable. The actual bit layout is not defined structurally in this chunk beyond encoded `UMask` values.

## Risks and Edge Cases

- The requested range starts mid-object, so any per-chunk tooling that treats this line slice as standalone JSON will fail. The full file remains a single valid array ending at line 17915.
- Several events have only machine-style `BriefDescription` values and no `PublicDescription`, especially `UNC_UPI_RxL_SLOT_BYPASS.*`, `UNC_UPI_TxL0P_CLK_ACTIVE.*`, many `UNC_U_M2U_MISC*` events, and `UNC_U_RACU_DRNG.*`. Consumers can expose names and encodings, but user-facing documentation is sparse.
- The `UNC_UPI_RxL_CRC_LLR_REQ_TRANSMIT` description says the Rx side receives `LLC_REQ_ACK` and avoids more `LLR_REQ_NACKs`; this may be a typo or terminology mismatch with LLR. Cross-check against vendor documentation before relying on exact wording.
- The `UNC_UPI_VNA_CREDIT_RETURN_OCCUPANCY` description contains a spelling error, `waitng`, which is harmless for parsing but visible in generated perf descriptions.
- Flit mask semantics are compositional. For `DATA`, the description says a data flit consumes all slots but count contribution depends on selected slot masks, so derived calculations can be wrong if users assume every data flit increments by exactly one.
- Some aggregate masks overlap with individual masks, for example `ALL_DATA`, `ALL_NULL`, `NON_DATA`, and slot masks in the flit families. They should be treated as alternative event encodings, not independent mutually exclusive state variables.
- UPI power-state events are per link and per direction. Comparing Tx-side state events with Rx-side activity from earlier chunks can be misleading unless link direction is accounted for.

## Unresolved Cross-Chunk References

- The first visible lines complete `UNC_UPI_RxL_BASIC_HDR_MATCH.WB_OPC`, whose `BriefDescription`, `EventName`, `EventCode`, and `PublicDescription` begin before line 16800.
- The receive-side header-match family that precedes this chunk is needed to compare `EventCode` `0x05` receive matches with the transmit-side `EventCode` `0x04` matches listed here.
- Some descriptions refer to related events not visible in this chunk, such as Flit Buffer Not Empty or cycles-not-empty events used for average occupancy calculations.
- UPI receive/transmit symmetry spans chunks: this chunk contains most Rx flit/buffer details and Tx flit/buffer details, but earlier chunks likely define additional Rx link power, Rx header-match, and possibly common interconnect events needed for a complete per-file map.

