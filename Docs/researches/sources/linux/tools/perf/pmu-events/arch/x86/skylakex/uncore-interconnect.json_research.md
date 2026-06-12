# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c2bf98a14e88_0001: lines 1-6273
- chunk_8f0e4afefc17_0002: lines 6274-11877
- chunk_bfb9164fbb7b_0003: lines 11878-13758

## Synthesized Findings

### chunk_c2bf98a14e88_0001 lines 1-6273

# Chunk Research: chunk_c2bf98a14e88_0001

Source: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`  
Line range: 1-6273

## Scope

This chunk is the opening portion of a Linux perf PMU event JSON table for SkylakeX uncore interconnect events. It begins the top-level JSON array at line 1 and covers 597 complete event objects plus the beginning of one additional event object whose `EventName` appears at line 6273 but whose remaining fields are outside this range.

The covered units are:

- `IRP`: 76 complete events for inbound request path, IIO/coherent operations, snoop responses, P2P queues, transactions, and IRP egress queues.
- `M2M`: 433 complete events for mesh-to-memory/CMS credit tracking, directory behavior, ring traffic, queue occupancy, tracker occupancy, and Tx/Rx ring pipeline state.
- `M3UPI`: 88 complete events plus one partial event start for M3-to-UPI/CMS credit, CHA/M2 credit, flit, and horizontal ring state.

## APIs And Data Schema

The primary API surface is declarative: each JSON object defines a perf event consumed by `tools/perf/pmu-events/jevents.py` and emitted into generated `pmu-events.c` data used by perf. Fields visible in this chunk include:

- `EventName`: user-facing perf event selector, e.g. `UNC_I_TRANSACTIONS.READS`, `UNC_M2M_DIRECTORY_HIT.CLEAN_A`, `UNC_M3UPI_MULTI_SLOT_RCVD.AD_SLOT0`.
- `EventCode`: hardware event select value, generally a hex string.
- `UMask`: unit-mask selector for sub-events, present for most grouped events but absent on some single-selector events such as clockticks or queue-wide counters.
- `Counter`: allowed counter indexes, commonly `0,1` for `IRP`, `0,1,2,3` for `M2M`, and `0,1,2` for `M3UPI`.
- `Unit`: uncore PMU block name (`IRP`, `M2M`, `M3UPI`) used to bind the event to the right PMU instance.
- `PerPkg`: package-scoped counting marker, almost always `1` in this chunk.
- `Experimental`: marks many events as experimental, affecting how tooling and users should treat stability.
- `BriefDescription` and `PublicDescription`: short and long descriptions surfaced by perf list/help output.

No metric fields such as `MetricName` or `ScaleUnit` appear in this chunk. These are raw PMU event definitions rather than derived metric formulas.

## Event Families

The `IRP` section covers:

- Cache and queue occupancy: `UNC_I_CACHE_TOTAL_OCCUPANCY.*`, `UNC_I_FAF_*`, `UNC_I_P2P_*`, and `UNC_I_TxS_REQUEST_OCCUPANCY`.
- Coherent operations: `UNC_I_COHERENT_OPS.*` for CL flushes, coherent reads, PCI reads, PCIITOM, RFO, and writeback/invalidation classes.
- Miscellaneous IRP state: `UNC_I_MISC0.*`, `UNC_I_MISC1.*`, and aggregate insert counters under `UNC_I_IRP_ALL.*`.
- Snoop responses: `UNC_I_SNOOP_RESP.*` for hit/miss and snoop opcode/data/invalidate categories.
- Inbound transactions: `UNC_I_TRANSACTIONS.*` for reads, writes, write prefetch/fast path, read prefetches, atomics, and other request types.
- Egress queues and credit stalls: `UNC_I_TxC_*`, `UNC_I_TxR2_*`, and `UNC_I_TxS_*`.

The `M2M` section is the largest part of the chunk and covers:

- CMS agent credit acquisition and occupancy by agent, lane type, and transgress target: `UNC_M2M_AG0_*`, `UNC_M2M_AG1_*`, and `UNC_M2M_TGR_*`.
- Bypass/direct routing events: `UNC_M2M_BYPASS_*`, `UNC_M2M_DIRECT2CORE_*`, and `UNC_M2M_DIRECT2UPI_*`.
- Directory behavior: `UNC_M2M_DIRECTORY_HIT.*`, `UNC_M2M_DIRECTORY_MISS.*`, `UNC_M2M_DIRECTORY_LOOKUP.*`, and `UNC_M2M_DIRECTORY_UPDATE.*`.
- Ring utilization and backpressure: `UNC_M2M_HORZ_RING_*`, `UNC_M2M_VERT_RING_*`, `UNC_M2M_RING_BOUNCES_*`, `UNC_M2M_RING_SINK_STARVED_*`, `UNC_M2M_RING_SRC_THRTL`, and `UNC_M2M_FAST_ASSERTED.*`.
- IMC read/write traffic and queue credits: `UNC_M2M_IMC_READS.*`, `UNC_M2M_IMC_WRITES.*`, `UNC_M2M_RPQ_*`, and `UNC_M2M_WPQ_*`.
- Tracker and prefetch CAM state: `UNC_M2M_TRACKER_*`, `UNC_M2M_WRITE_TRACKER_*`, and `UNC_M2M_PREFCAM_*`.
- Receive/transmit pipeline state: `UNC_M2M_RxC_*`, `UNC_M2M_RxR_*`, `UNC_M2M_TxC_*`, `UNC_M2M_TxR_HORZ_*`, `UNC_M2M_TxR_VERT_*`, and related no-credit/starvation counters.

The covered `M3UPI` section mirrors part of the M2M/CMS schema for UPI-facing traffic:

- CMS agent AD/BL credit acquisition and occupancy by transgress target: `UNC_M3UPI_AG0_*` and `UNC_M3UPI_AG1_*`.
- CHA and M2 credit pressure: `UNC_M3UPI_CHA_AD_CREDITS_EMPTY.*` and `UNC_M3UPI_M2_BL_CREDITS_EMPTY.*`.
- Clock and directional sent events: `UNC_M3UPI_CLOCKTICKS`, `UNC_M3UPI_CMS_CLOCKTICKS`, `UNC_M3UPI_D2C_SENT`, and `UNC_M3UPI_D2U_SENT`.
- Ring and flit state: `UNC_M3UPI_HORZ_RING_*`, `UNC_M3UPI_MULTI_SLOT_RCVD.*`, `UNC_M3UPI_FAST_ASSERTED.*`, and the start of `UNC_M3UPI_RING_BOUNCES_HORZ.*`.

## Control Flow

There is no executable control flow in this source file. Build/runtime flow is external:

1. The perf build system includes `tools/perf/pmu-events/arch` JSON files as inputs.
2. `tools/perf/pmu-events/jevents.py` reads event dictionaries and normalizes fields such as `EventName`.
3. Generated `pmu-events.c` exposes the table through perf's PMU event map.
4. Runtime perf commands such as `perf list` and `perf stat -e <event>` consume the generated event data and map the selected event to the relevant uncore PMU unit, event code, unit mask, and counter constraints.

The only ordering dependency inside this chunk is JSON array/object syntax and grouping by hardware unit/family. Event order is useful for readability and generated output stability, but the event names and field values are the semantic contract.

## State And Semantics

This chunk represents hardware counter configuration state, not software state. The state encoded by each complete event includes:

- The target uncore PMU block through `Unit`.
- The hardware selector through `EventCode` plus optional `UMask`.
- Counter scheduling constraints through `Counter`.
- Package aggregation through `PerPkg`.
- Stability classification through `Experimental`.
- Human-readable semantics through descriptions.

Many event families share one `EventCode` and differentiate sub-events only by `UMask`; examples include IRP transactions (`0x11`), M2M directory hit/miss/update families, M2M/M3UPI ring in-use events, and M3UPI multi-slot flit events (`0x3E`). Tooling must preserve the exact `UMask` values to avoid collapsing distinct sub-events.

Occupancy and cycles-full events are accumulated over cycles, while insert/acquired/transaction events count occurrences. Public descriptions sometimes imply derived ratios, such as using occupancy with insert/allocation counters to estimate average latency; no such derived metrics are defined in this chunk.

## Dependencies

Visible dependencies include:

- Linux perf PMU event JSON schema and generated-code path under `tools/perf/pmu-events`.
- `jevents.py` and related build rules that parse these JSON objects into C event tables.
- The SkylakeX model directory and x86 PMU mapfile machinery that selects this table for matching CPUs.
- Hardware PMU semantics for SkylakeX uncore units `IRP`, `M2M`, and `M3UPI`.
- Intel uncore interconnect terminology used by event names/descriptions: AD, AK, BL, IV rings; CMS agents; transgress targets; CHA/IIO/IMC/M2/UPI; NCB/NCS; directory states.

## Risks And Edge Cases

- The requested range is not a standalone valid JSON document: it starts the file but stops mid-object at line 6273. Consumers must parse the full source file, not this line range alone.
- The partial `UNC_M3UPI_RING_BOUNCES_HORZ.AK` object has only `BriefDescription`, `Counter`, `EventCode`, and `EventName` visible in this chunk; its `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit` fields continue after the range.
- Most entries are marked `Experimental`, so downstream documentation should avoid implying stable architectural guarantees for those events.
- Counter constraints differ by unit (`IRP` 0-1, `M2M` 0-3, `M3UPI` 0-2). Incorrectly treating all events as schedulable on all counters would produce invalid or unreliable perf event programming.
- Several grouped events rely on repeated `EventCode` values with different `UMask` values; deduplicating by `EventCode` alone would lose event definitions.
- Some descriptions contain typos or dense hardware jargon, for example `PCIDCAHin5t` in the brief description for `UNC_I_COHERENT_OPS.PCIDCAHINT`; automated docs should preserve event names but may need review before presenting descriptions as polished prose.
- A few event families have asymmetric suffix coverage in this chunk, such as selected multi-slot flit masks and ring/starvation families. This may be intentional hardware coverage, but cross-file comparison is needed before treating omissions as errors.

## Unresolved Cross-Chunk References

- `UNC_M3UPI_RING_BOUNCES_HORZ.AK` begins at lines 6269-6273 and continues in the next chunk.
- Sibling M3UPI ring bounce events following `AD` and `AK`, including at least `BL` and `IV`, are outside the requested range.
- Additional `M3UPI` ring, receive/transmit, packet, and UPI-specific event families likely continue beyond line 6273 and must be researched in later chunks before summarizing the whole `uncore-interconnect.json` file.
- The top-level JSON array closes after this chunk; this chunk cannot establish final file-level completeness or schema validity on its own.


### chunk_8f0e4afefc17_0002 lines 6274-11877

# Chunk Research: chunk_8f0e4afefc17_0002

Source: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`
Line range: 6274-11877

## Scope

This chunk is a middle slice of the Skylake-X uncore interconnect PMU event table. It contains declarative JSON event records for the `M3UPI` unit, mostly covering mesh/ring, RxC, RxR, TxC, TxR, UPI-peer-credit, vertical-ring-in-use, and the beginning of VN0 credit-use event families.

The slice is not aligned to JSON object boundaries. It starts at lines 6274-6279 in the tail of a previous `UNC_M3UPI_RING_BOUNCES_HORZ.AK` record whose `EventName` and leading fields are outside this chunk, and it ends at line 11877 inside `UNC_M3UPI_VN0_CREDITS_USED.WB`, before that record's trailing `UMask`, `Unit`, and object close.

## APIs And Data Model

- The file is JSON PMU metadata consumed by Linux perf's pmu-events pipeline, not executable C. Each object acts as an event-definition API surface exposed through perf event names such as `UNC_M3UPI_RxC_ARB_LOST_VN0.AD_REQ`.
- Visible fields follow the standard perf event JSON schema:
  - `EventName`: public symbolic name selected by perf users and tools.
  - `EventCode`: low-level hardware event selector, shared by a family of variants.
  - `UMask`: subevent selector for channel, virtual network, agent, queue, slot, or condition.
  - `BriefDescription` and usually `PublicDescription`: user-facing documentation.
  - `Counter`: allowed hardware counter set, usually `0,1,2`; the `STALL_NO_TxR_HORZ_CRD_*` family uses counter `0`.
  - `Unit`: all visible `Unit` entries are `M3UPI`.
  - `PerPkg`: package-scoped uncore event marker.
  - `Experimental`: all complete visible event families in this chunk are marked experimental.
- There are 513 visible `EventName` lines in the requested range. Because the range starts and ends inside records, aggregate field counts do not correspond exactly to complete event-object counts.

## Event Families

- Ring bounce and starvation, lines 6274-6440: horizontal and vertical ring bounce events, sink-starvation events, and `UNC_M3UPI_RING_SRC_THRTL`. The visible complete records include horizontal `BL`/`IV`, vertical `AD`/`AK`/`BL`/`IV`, horizontal sink starvation for `AD`/`AK`/`AK_AG1`/`BL`/`IV`, and vertical sink starvation for `AD`/`AK`/`BL`/`IV`.
- RxC arbitration, lines 6449-6977: `ARB_LOST`, `ARB_NOAD_REQ`, and `ARB_NOCRED` split across `VN0` and `VN1`, each with `AD_REQ`, `AD_RSP`, `AD_SNP`, `BL_NCB`, `BL_NCS`, `BL_RSP`, and `BL_WB` variants. `ARB_MISC` adds parallel AD/BL wins, no-progress cases, and VN0/VN1 parallel-bias events.
- RxC bypass/collision/credit, lines 6988-7285: bypass reasons, collision events per virtual network and message class, credit miscellaneous events, and credit occupancy events such as `D2K_CRD`, `FLITS_IN_FIFO`, `P1P_TOTAL`, `TxQ_CRD`, and `VNA_IN_USE`.
- RxC queue activity and flit generation, lines 7296-7906: non-empty cycles, data/flit not-sent reasons, BL flit-generation stalls, flits sent by message/slot count, BL slotting conditions, header-generation conditions, and flit-not-sent outcomes.
- RxC held, inserts, occupancy, packing miss, SMI3 prefetch, and VNA credit, lines 7917-8573: held-message reasons, inserts and occupancy by `VN0`/`VN1` and message class, packing misses, SMI3 prefetch lifecycle events, and VNA credit state/correction/use events.
- RxR events, lines 8584-8892: busy-starved, bypass, credit-starved, inserts, and occupancy for ring receive-side channels. Variants distinguish bounce traffic (`*_BNC`), credit traffic (`*_CRD`), AK, BL, IV, and a visible `IFV` credit-starved variant.
- TxR horizontal credit stalls, lines 8903-9156: no-TxR-horizontal-credit stalls for AD/BL, agent group `AG0`/`AG1`, and target groups `TGR0` through `TGR5`. These records use `Counter: "0"` rather than the common `0,1,2`.
- TxC events, lines 9167-10391: AD and BL arbitration failures, FLQ bypass, FLQ cycles non-empty, FLQ inserts, FLQ occupancy, snoop-filter groups, speculative arbitration credit/new-message/no-other-pending events, and AK FLQ insert/occupancy single events.
- TxR horizontal events, lines 10402-10886: horizontal ring ADS used, bypass, full cycles, non-empty cycles, inserts, NACK, occupancy, and starved conditions. Variants cover AD/AK/BL/IV bounce and credit classes as applicable.
- TxR vertical events, lines 10897-11491: vertical ADS used, bypass, full cycles, non-empty cycles, inserts, NACK, occupancy, and starved events. Variants distinguish `AD_AG0`, `AD_AG1`, `AK_AG0`, `AK_AG1`, `BL_AG0`, `BL_AG1`, and `IV`.
- UPI peer credits and prefetch, lines 11502-11656: peer AD and BL credit-empty events by VN/message class plus VNA, and a single `UNC_M3UPI_UPI_PREFETCH_SPAWN` event.
- Vertical ring in-use, lines 11665-11808: AD, AK, BL, and IV vertical ring in-use events. AD/AK/BL are split into `UP_EVEN`, `UP_ODD`, `DN_EVEN`, and `DN_ODD`; IV has only `UP` and `DN`.
- VN0 credit used, lines 11819-11877: beginning of `UNC_M3UPI_VN0_CREDITS_USED`, with visible `NCB`, `NCS`, `REQ`, `RSP`, `SNP`, and partial `WB` records.

## Control Flow

There is no local runtime control flow in this JSON source. The effective flow is external:

1. The pmu-events build tooling parses the JSON array and converts event objects into perf's generated event tables.
2. At runtime, perf matches a user-selected `EventName` against the generated Skylake-X uncore event table.
3. Perf programs the M3UPI PMU using the record's `EventCode`, `UMask`, valid `Counter` set, package scope, and unit name.
4. User-facing descriptions are surfaced in commands such as `perf list` and in tooling that consumes the generated event metadata.

Within the chunk, the naming pattern is the closest thing to control structure: broad hardware blocks (`RxC`, `RxR`, `TxC`, `TxR`, ring, UPI peer) are expanded into matrix-like variants over virtual network (`VN0`/`VN1`), message class (`REQ`, `RSP`, `SNP`, `WB`, `NCB`, `NCS`), direction (`UP`/`DN`), parity (`EVEN`/`ODD`), agent group, target group, and queue/flit state.

## State

- Hardware state represented by these records includes ring occupancy/use, bounce and sink-starvation cycles, source throttling, arbitration losses, no-credit conditions, bypasses, collisions, queue occupancy, inserts, held messages, packing misses, prefetch activity, VNA/VN0 credit use, peer credit emptiness, and Tx/Rx ring full/non-empty/starved states.
- Logical protocol state is encoded in suffixes:
  - `VN0`, `VN1`, and `VNA` separate virtual networks and shared credit pools.
  - `AD`, `AK`, `BL`, and `IV` identify ring or protocol channels.
  - `REQ`, `RSP`, `SNP`, `WB`, `NCB`, and `NCS` identify message classes.
  - `AG0`, `AG1`, `TGR0`-`TGR5`, `UP`, `DN`, `EVEN`, and `ODD` refine routing or target dimensions.
- All visible events are package-scoped uncore events for `M3UPI`, so the state is not per logical CPU. Counter choice is part of the state contract because most records allow counters `0,1,2`, while the visible horizontal TxR credit-stall target-group records are restricted to counter `0`.

## Dependencies

- Perf's pmu-events JSON parser and generated table format must understand the fields used here: `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.
- Correct behavior depends on Skylake-X M3UPI uncore PMU programming semantics for event codes `0x1C` through `0xD6` visible in this slice, especially where one `EventCode` is reused with many `UMask` values.
- The meaning of abbreviations such as `AD`, `AK`, `BL`, `IV`, `BNC`, `CRD`, `FLQ`, `SMI3`, `VNA`, `VN0`, `VN1`, `D2K`, `P1P`, and `TxQ` is defined by Intel uncore/UPI documentation and by adjacent event descriptions elsewhere in this source file.
- Cross-file consumers in perf decide how `Experimental` affects display and whether `PerPkg` changes aggregation or alias naming. This chunk only supplies metadata.
- The JSON array delimiters and complete neighboring records are outside this range, so syntactic validity depends on source lines before 6274 and after 11877.

## Risks And Edge Cases

- Boundary split: line 6274 starts inside a previous horizontal ring-bounce `AK` object. A chunk-only parser would see trailing fields without `BriefDescription`, `Counter`, `EventCode`, or `EventName`.
- Boundary split: line 11877 stops inside `UNC_M3UPI_VN0_CREDITS_USED.WB`; its `UMask`, `Unit`, and closing object lines are outside the chunk.
- Several visible descriptions appear mismatched to their event-name suffixes. For example, `UNC_M3UPI_VN0_CREDITS_USED.NCB` has brief text saying `WB on BL`, while `UNC_M3UPI_VN0_CREDITS_USED.WB` has brief text saying `RSP on BL`; similar NCB/NCS/WB wording should be checked against adjacent chunks or the original source of the event table.
- Because many families share the same `EventCode` and differ only by `UMask`, duplicate or wrong masks would silently redirect a named event to the wrong hardware subcondition. The repeated matrix patterns make copy/paste mistakes plausible.
- `Counter: "0"` is restricted to the `STALL_NO_TxR_HORZ_CRD_*` family in this range. Tooling or documentation that assumes all M3UPI events can use counters `0,1,2` would mishandle these stall events.
- The `Experimental` marker is pervasive. Users and higher-level tools should treat these aliases as lower-stability metadata than non-experimental perf events.
- Ring direction descriptions in the vertical ring-in-use records explain that `UP`/`DN` map differently depending on left/right side of the ring and CBo position. Consumers that aggregate naively across CBo positions may combine physically different rings.
- Some descriptions omit `PublicDescription` in the ring sink-starvation/source-throttle area, relying only on `BriefDescription`. Documentation generated from `PublicDescription` alone would lose those events' explanations.

## Unresolved Cross-Chunk References

- The complete object for `UNC_M3UPI_RING_BOUNCES_HORZ.AK` begins before line 6274.
- The complete object for `UNC_M3UPI_VN0_CREDITS_USED.WB` continues after line 11877, and the later `VN0_NO_CREDITS` family begins immediately after this chunk.
- Earlier chunks likely contain the start of the `M3UPI` unit and preceding event families such as multi-slot receive events and the missing horizontal ring-bounce `AD`/`AK` records.
- Later chunks are needed to finish VN0 credit events and cover additional credit/no-credit or other M3UPI families after line 11877.
- The perf parser, generated C table representation, and Skylake-X uncore PMU implementation are outside this JSON chunk, so exact runtime validation, counter allocation, and alias-display behavior cannot be proven from this slice alone.


### chunk_bfb9164fbb7b_0003 lines 11878-13758

# Chunk Research: chunk_bfb9164fbb7b_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-interconnect.json`
Line range: 11878-13758

## Scope

This chunk is the final data-only slice of the Skylake X uncore interconnect PMU event JSON file. It contains JSON event objects consumed by perf's pmu-events generation pipeline; it has no executable code, functions, classes, local variables, or runtime branches.

The requested range starts at line 11878 inside the tail of an existing `UNC_M3UPI_VN0_CREDITS_USED.WB` object from the previous chunk. It then covers complete event objects for the end of `M3UPI`, one deprecated `M2M` alias, most of the `UPI` event catalog, and the final `UBOX` event objects. The range ends at line 13758 with the closing `]` of the JSON array, so this chunk includes the file trailer but not the file opening.

## APIs And Data Defined

The API surface is a set of perf PMU event descriptors. Each event object maps a user-visible event name to hardware event-select fields and metadata:

- `EventName`: the perf event mnemonic, for example `UNC_UPI_RxL_FLITS.ALL_DATA`.
- `EventCode`: the event select value programmed by the uncore PMU driver.
- `UMask`: the unit mask when the event has subselectors.
- `Unit`: the uncore PMU unit name, mainly `M3UPI`, `UPI`, and `UBOX` in this chunk, plus one `M2M` compatibility entry.
- `Counter`: the valid counter set, usually `0,1,2,3` for `UPI`, `0,1,2` for `M3UPI`, `0,1` for `UBOX`, and `FIXED` for `UNC_U_CLOCKTICKS`.
- `PerPkg`: all visible complete events are package-scoped.
- `Experimental` and `Deprecated`: optional flags that affect stability expectations and replacement guidance.
- `BriefDescription` and `PublicDescription`: text used for event help and generated tables.

Visible event families:

- `UNC_M3UPI_VN0_NO_CREDITS.*`, `UNC_M3UPI_VN1_CREDITS_USED.*`, and `UNC_M3UPI_VN1_NO_CREDITS.*` count M3-to-UPI virtual-network credit usage or no-credit cycles by message class: `REQ`, `SNP`, `RSP`, `WB`, `NCB`, and `NCS`.
- `UNC_NoUnit_TxC_BL.DRS_UPI` is a deprecated `M2M` event that points users to `UNC_M2M_TxC_BL.DRS_UPI`.
- `UNC_UPI_CLOCKTICKS`, direct-attempt events, flow-queue credit events, M3 bypass/RxQ blocked events, PHY and L1/L0/L0p power-state events, and slot-2 request-source events describe link clocks, link power, and internal UPI queue pressure.
- `UNC_UPI_RxL_BASIC_HDR_MATCH.*` and `UNC_UPI_TxL_BASIC_HDR_MATCH.*` describe receive/transmit path basic-header matching by message class and opcode-select variants.
- `UNC_UPI_RxL_FLITS.*` and `UNC_UPI_TxL_FLITS.*` describe received/transmitted FLIT classes, slots, data, protocol header, LLCRD, LLCTRL, idle, null, and non-data categories.
- `UNC_UPI_RxL_BYPASSED.*`, `UNC_UPI_RxL_INSERTS.*`, `UNC_UPI_RxL_OCCUPANCY.*`, and `UNC_UPI_RxL_SLOT_BYPASS.*` describe Rx queue bypass, allocation, occupancy, and slot-to-RxQ bypass routing.
- `UNC_UPI_RxL_CRC_ERRORS` and `UNC_UPI_RxL_CRC_LLR_REQ_TRANSMIT` cover CRC and link-layer retry request behavior.
- `UNC_UPI_RxL_CREDITS_CONSUMED_VNA/VN0/VN1`, `UNC_UPI_VNA_CREDIT_RETURN_BLOCKED_VN01`, and `UNC_UPI_VNA_CREDIT_RETURN_OCCUPANCY` expose UPI credit consumption and return state.
- Deprecated `UNC_UPI_RxL_HDR_MATCH.*`, `UNC_UPI_TxL_HDR_MATCH.*`, `UNC_UPI_RxL_FLITS.NULL`, `UNC_UPI_RxL_FLITS.PROT_HDR`, `UNC_UPI_TxL_FLITS.NULL`, and `UNC_UPI_TxL_FLITS.PROT_HDR` remain as compatibility aliases or obsolete names with replacement hints where available.
- `UNC_UPI_TxL_BYPASSED`, `UNC_UPI_TxL_INSERTS`, and `UNC_UPI_TxL_OCCUPANCY` describe transmit queue bypass, allocation, and occupancy.
- `UNC_U_CLOCKTICKS`, `UNC_U_EVENT_MSG.*`, `UNC_U_LOCK_CYCLES`, `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`, `UNC_U_RACU_DRNG.*`, and `UNC_U_RACU_REQUESTS` describe UBOX fixed clock ticks, event messages, lock/split-lock cycles, PHOLD cycles, DRNG requests, and RACU requests.

## Control Flow

There is no direct control flow in this chunk. The logical data ordering is:

1. Finish an M3UPI VN0 credits-used object started before the line range.
2. Emit M3UPI VN0 no-credit and VN1 credit/no-credit event variants.
3. Preserve one deprecated no-unit `M2M` alias.
4. Emit UPI link, power, queue, receive, transmit, FLIT, header-match, CRC, credit, and occupancy events.
5. Emit the final UBOX event descriptors and close the JSON array.

Runtime control flow is external. During a perf build, `tools/perf/pmu-events/jevents.py` reads JSON event files under `tools/perf/pmu-events/arch`, validates/parses the objects, and generates `pmu-events.c` tables. At perf runtime, event lookup code uses the generated tables to expose names, descriptions, event codes, unit masks, units, counter constraints, and deprecation metadata to users and to uncore PMU event setup.

## State And Data Effects

This chunk mutates no software or hardware state by itself. It is declarative metadata.

The represented state is Skylake X uncore hardware event selection. When consumed by perf, entries can affect which uncore PMU event code and unit mask are programmed for a named event. The `PerPkg` flag identifies package-scope counting, `Counter` constrains which counters are valid, and `Unit` routes the event to the relevant uncore PMU instance namespace.

Several entries are diagnostic counters for internal link state rather than normal traffic counters. Examples include L0/L0p/L1 power-state cycles, PHY init cycles, flow-queue credit starvation, M3 bypass or RxQ blocks, CRC errors, link-layer retry requests, VNA credit return occupancy, and Rx/Tx queue occupancy. Many entries have `Experimental: "1"`, signaling weaker stability or support guarantees than ordinary public events.

## Dependencies

- The file is part of the x86 Skylake X pmu-events model selected through `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv`, where Skylake X model identifiers map to the `skylakex` directory.
- `sources/linux/tools/perf/pmu-events/Build` invokes `pmu-events/jevents.py` to generate C event tables from JSON files, unless perf is built with generated events disabled.
- The generated event table schema depends on standard pmu-events JSON keys such as `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, `PerPkg`, `BriefDescription`, `PublicDescription`, `Experimental`, and `Deprecated`.
- Runtime interpretation depends on perf uncore PMU support for Skylake X units named here, especially `M3UPI`, `UPI`, `UBOX`, and the deprecated `M2M` alias entry.
- Hardware semantics for UPI message classes, virtual-network credits, FLIT slots, link states, CRC/LLR behavior, and UBOX RACU/DRNG events are defined outside this JSON file.

## Risks And Invariants

- JSON validity is a hard invariant. This chunk starts mid-object but ends with the file-level closing array bracket; merged with previous chunks it must remain a valid array of objects.
- Event names are user-facing APIs. Renaming or removing non-deprecated names can break scripts and documentation that invoke perf events by mnemonic.
- `Deprecated: "1"` objects intentionally remain present. Consumers should prefer the replacement events named in `BriefDescription`, but deleting aliases may break compatibility.
- `EventCode` plus `UMask` pairings are the core hardware contract. A wrong value can silently count a different hardware condition while still parsing and building successfully.
- Counter constraints differ by unit: M3UPI uses `0,1,2`, UPI uses `0,1,2,3`, UBOX mostly uses `0,1`, and `UNC_U_CLOCKTICKS` uses `FIXED`. Treating them as interchangeable can produce invalid event scheduling.
- Many `UPI_*_BASIC_HDR_MATCH.*_OPC` masks rely on opcode selection encoded in `UMask[7:4]` per the descriptions. This JSON lists base event variants but does not show how a user supplies or composes custom opcode filters.
- Several descriptions contain visible spelling or terminology inconsistencies, such as QPI wording in VN1 descriptions, `Ulra`, `coutns`, `waitng`, and `bypasssed`. These are documentation quality risks rather than parser risks.
- `UNC_UPI_RxL_HDR_MATCH.WB` has deprecated `UMask` `0xb`, while its replacement `UNC_UPI_RxL_BASIC_HDR_MATCH.WB` uses `0xd`; compatibility behavior should be checked before assuming a simple alias.
- The first visible line is only `UMask`/`Unit` for an object whose identifying fields are before the range. Any chunk merge must preserve that boundary context.

## Unresolved Cross-Chunk References

- Lines before 11878 contain the start of the `UNC_M3UPI_VN0_CREDITS_USED.WB` object whose final `UMask` and `Unit` fields appear at this chunk boundary.
- Earlier chunks contain the file opening bracket, any model-level context implied by preceding event families, and most M3UPI event families before VN0/VN1 credit/no-credit completion.
- Replacement target `UNC_M2M_TxC_BL.DRS_UPI` is not defined in this requested range; it may appear earlier in this file or another Skylake X uncore PMU JSON file.
- The `UNC_UPI_*_BASIC_HDR_MATCH.*_OPC` entries reference opcode selection in `UMask[7:4]`, but this chunk does not include a table of opcode values or an example composition syntax.
- Runtime users of these entries, generated `pmu-events.c`, uncore PMU driver code, and any tests that validate event names or aliases are outside this chunk.

