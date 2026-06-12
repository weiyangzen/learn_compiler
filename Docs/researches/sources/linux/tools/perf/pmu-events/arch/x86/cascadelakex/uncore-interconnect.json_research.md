# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a4b496cb446b_0001: lines 1-6281
- chunk_9f47a43004dd_0002: lines 6282-11954
- chunk_dc5a93c7d666_0003: lines 11955-13859

## Synthesized Findings

### chunk_a4b496cb446b_0001 lines 1-6281

# Chunk Research: chunk_a4b496cb446b_0001

Source: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json`
Line range: 1-6281

## Scope And Role

This chunk is the opening portion of the Cascade Lake X perf PMU event table for uncore interconnect-related events. It is declarative JSON consumed by the Linux `tools/perf/pmu-events` pipeline rather than executable code. Each JSON object is an event descriptor that perf can expose by name, map to a PMU unit, and encode into uncore event selector fields.

Lines 1-6281 include 599 visible `EventName` entries: 76 `IRP` (`UNC_I_*`) events, 445 `M2M` (`UNC_M2M_*`) events, and 78 complete or partially visible `M3UPI` (`UNC_M3UPI_*`) events. The chunk begins at the JSON array opener and ends inside the `UNC_M3UPI_M2_BL_CREDITS_EMPTY.IIO5_NCB` object; that object and the surrounding `UNC_M3UPI_M2_BL_CREDITS_EMPTY` family continue in the next chunk.

## APIs And Data Contracts

The API surface is the perf PMU event descriptor schema used by the x86 PMU event generator:

- `EventName` is the user-facing symbolic perf event name, grouped by unit and event family, for example `UNC_I_COHERENT_OPS.RFO`, `UNC_M2M_DIRECTORY_HIT.CLEAN_S`, or `UNC_M3UPI_HORZ_RING_AD_IN_USE.LEFT_EVEN`.
- `Unit` selects the uncore PMU block that owns the event. This chunk uses `IRP`, `M2M`, and `M3UPI`.
- `EventCode` is the hardware event select value, represented as a stringified hex value.
- `UMask` is the unit mask selector. Families commonly share one `EventCode` and distinguish subevents with one-bit or aggregate masks.
- `Counter` restricts which counters in the unit can count the event. `IRP` events generally use counters `0,1`; `M2M` events generally use `0,1,2,3`; `M3UPI` events generally use `0,1,2`, with a visible exception where `UNC_M3UPI_AG1_BL_CRD_OCCUPANCY.*` uses only counter `0`.
- `PerPkg: "1"` marks the events as package-scoped uncore measurements.
- `BriefDescription` and optional `PublicDescription` provide perf help text. Some events only have brief text; others carry detailed topology or queue semantics.
- `Experimental: "1"` marks most visible events as experimental. A few IRP events such as `UNC_I_CACHE_TOTAL_OCCUPANCY.MEM`, `UNC_I_COHERENT_OPS.PCITOM`, `UNC_I_COHERENT_OPS.RFO`, `UNC_I_FAF_INSERTS`, `UNC_I_FAF_OCCUPANCY`, and `UNC_I_TRANSACTIONS.WRITES` are visible without the experimental flag.
- `Deprecated: "1"` appears on selected credit-cycle events: `UNC_M2M_RPQ_CYCLES_NO_SPEC_CREDITS.CHN0..CHN2` and `UNC_M2M_WPQ_CYCLES_NO_REG_CREDITS.CHN0..CHN2`.

There are no `MetricName`, `MetricExpr`, `ScaleUnit`, `Filter`, `MSRIndex`, `MSRValue`, `EdgeDetect`, or similar derived metric/configuration fields in this line range.

## Event Families Covered

### IRP events, lines 1-775

The `UNC_I_*` descriptors cover inbound request pipeline and coherent traffic behavior:

- Cache and request occupancy: `UNC_I_CACHE_TOTAL_OCCUPANCY.*`, `UNC_I_FAF_OCCUPANCY`, `UNC_I_P2P_OCCUPANCY`, `UNC_I_TxS_REQUEST_OCCUPANCY`, and transmit cache occupancy families for BL DRS/NCB/NCS traffic.
- Clock and queue activity: `UNC_I_CLOCKTICKS`, `UNC_I_FAF_FULL`, `UNC_I_FAF_INSERTS`, `UNC_I_FAF_TRANSACTIONS`, `UNC_I_P2P_INSERTS`, and `UNC_I_IRP_ALL.*`.
- Coherency operations: `UNC_I_COHERENT_OPS.*` distinguishes CLFLUSH, CRd, DRd, PCI read/current, PCI-to-modified, RFO, PCIDCAHINT, and writeback-modified-to-invalid variants.
- Miscellaneous fast/slow path and secondary insert events: `UNC_I_MISC0.*` and `UNC_I_MISC1.*`.
- Peer-to-peer transaction classes: `UNC_I_P2P_TRANSACTIONS.*` distinguishes completions, local/remote, target-match, messages, reads, and writes.
- Snoop responses and transaction classes: `UNC_I_SNOOP_RESP.*` and `UNC_I_TRANSACTIONS.*` group hit/miss/snoop-code/snoop-data/snoop-invalidate responses and atomic/read/write/prefetch transaction classes.
- Transmit-side stalls and inserts: `UNC_I_TxC_*`, `UNC_I_TxR2_*`, and `UNC_I_TxS_*`.

### M2M events, lines 776-5426

The `UNC_M2M_*` descriptors dominate the chunk and describe mesh-to-memory or memory-side interconnect state:

- Agent credit acquisition and occupancy: `AG0`/`AG1`, `AD`/`BL`, `CRD_ACQUIRED`, `CREDITS_ACQUIRED`, and `CRD_OCCUPANCY` families enumerate target groups `TGR0..TGR5`.
- Bypass and direct routing decisions: `BYPASS_M2M_Egress`, `BYPASS_M2M_INGRESS`, `DIRECT2CORE_*`, and `DIRECT2UPI_*`.
- Directory state events: `DIRECTORY_HIT`, `DIRECTORY_MISS`, `DIRECTORY_LOOKUP`, and `DIRECTORY_UPDATE` split clean/dirty and A/I/P/S state transitions.
- Horizontal and vertical ring utilization: `HORZ_RING_*_IN_USE`, `VERT_RING_*_IN_USE`, `RING_BOUNCES_*`, `RING_SINK_STARVED_*`, and `RING_SRC_THRTL` track AD, AK, BL, and IV ring directions, sides, and even/odd rings.
- IMC and PMM traffic: `IMC_READS.*`, `IMC_WRITES.*`, `PMM_RPQ_CYCLES_REG_CREDITS.CHN*`, and `PMM_WPQ_CYCLES_REG_CREDITS.CHN*`.
- Prefetch CAM and tracker state: `PREFCAM_*`, `TRACKER_*`, `TRACKER_PENDING_OCCUPANCY`, `WRITE_TRACKER_*`, `RPQ_*`, and `WPQ_*`.
- Receiver-side queues and routers: `RxC_*`, `RxR_BUSY_STARVED.*`, `RxR_BYPASS.*`, `RxR_CRD_STARVED.*`, `RxR_INSERTS.*`, and `RxR_OCCUPANCY.*`.
- Transmit cache/router state: `TxC_AD_*`, `TxC_AK*`, `TxC_BL*`, `TxR_HORZ_*`, and `TxR_VERT_*` cover credits, full/non-empty cycles, inserts, nacks, occupancy, bypass, starvation, and sideband traffic.
- Credit-stall and tag-hit events: `STALL_NO_TxR_HORZ_CRD_*`, `TAG_HIT.*`, `TGR_AD_CREDITS`, and `TGR_BL_CREDITS`.

Several `M2M` families are regular enumerations over channels (`CH0..CH2`), target groups (`TGR0..TGR5`), traffic classes (`AD_BNC`, `AD_CRD`, `AK_BNC`, `BL_BNC`, `BL_CRD`, `IV_BNC`), CMS instances (`CMS0`, `CMS1`), and ring directions/sides.

### M3UPI events, lines 5431-6281

The visible `UNC_M3UPI_*` entries begin a parallel event space for M3-to-UPI interconnect behavior:

- `AG0` and `AG1` AD/BL credit families mirror the early `M2M` target-group structure with `TGR0..TGR5`.
- `CHA_AD_CREDITS_EMPTY.*` splits empty CHA AD credits by request, snoop, VNA, and writeback subtypes.
- `CLOCKTICKS` and `CMS_CLOCKTICKS` provide unit clock counters.
- `D2C_SENT` and `D2U_SENT` count direct-to-core and direct-to-UPI sends.
- `EGRESS_ORDERING.*`, `FAST_ASSERTED.*`, and `HORZ_RING_*_IN_USE.*` expose ordering and ring activity for AD, AK, BL, and IV rings.
- `M2_BL_CREDITS_EMPTY.*` starts at line 6240. Complete visible entries include `IIO0_IIO1_NCB`, `IIO2_NCB`, `IIO3_NCB`, and `IIO4_NCB`; `IIO5_NCB` starts at line 6280 but is incomplete in this chunk.

## Control Flow Implied By The Data

There is no local control flow in this JSON file. The runtime flow is external and data-driven:

1. Perf's PMU event tooling parses this JSON file as an array of event descriptor objects.
2. The event generator or runtime event resolver associates `Unit` with an uncore PMU type and exposes `EventName` aliases to users.
3. When a user requests an event, perf combines `EventCode`, `UMask`, and any supported descriptor flags into the hardware config accepted by the corresponding uncore PMU driver.
4. Counter allocation honors the descriptor's `Counter` list. If the chosen PMU counter is not listed, scheduling the event can fail or require a different counter.
5. `PerPkg` affects aggregation and scoping: events measure package-level uncore units rather than per-thread core PMUs.
6. `Deprecated` and `Experimental` are advisory metadata for event visibility, documentation, and user expectations; they do not define local code branches here.

## State Represented

- IRP state: outstanding read/write occupancy, coherent operation counts, fire-and-forget queue occupancy/inserts, peer-to-peer traffic, snoop responses, transaction classes, and transmit queue stalls.
- M2M state: AD/AK/BL/IV ring utilization, credit acquisition/occupancy, bypass decisions, directory hit/miss/update states, IMC/PMM read/write traffic, prefetch CAM pressure, RPQ/WPQ credit pressure, tracker occupancy, receive/transmit router occupancy, nacks, and starvation.
- M3UPI state: M3UPI agent credit pressure, CHA AD credit emptiness, direct send activity, egress ordering, fast assertions, horizontal ring use, and the beginning of M2 BL credit-empty masks.
- Descriptor metadata state: per-unit counter constraints, package scope, experimental/deprecated classification, and brief/public event descriptions.

## Dependencies And Integration Points

- This file depends on the Linux perf PMU event JSON schema used under `tools/perf/pmu-events`. The schema is implicit in the generator and perf tooling, not declared in this file.
- It integrates with the `cascadelakex` architecture PMU event directory. Other JSON files in that directory likely supply core, memory-controller, UPI, and additional uncore events that are merged into generated event tables.
- Hardware meanings are externally defined by Intel Cascade Lake X uncore PMU documentation and by the kernel/perf uncore PMU drivers that interpret event select, umask, unit, and counter availability.
- Event families share hardware selectors: many subevents with the same `EventCode` differ only by `UMask`. Consumers and documentation generators must preserve both fields, not deduplicate by name prefix or event code alone.
- Later chunks of this same file are required to complete the `M3UPI` section and the JSON array syntax.

## Risks And Edge Cases

- The line range ends in the middle of a JSON object. A parser cannot process lines 1-6281 alone as valid JSON, and any chunk-level tooling must treat the boundary as partial.
- `EventCode` and `UMask` are strings, not numeric JSON values. Consumers must parse the hex strings according to the perf event schema.
- Repeated descriptions and regular masks make copy/paste or generator mistakes hard to spot manually. Examples include repeated ring topology text and repeated credit-empty descriptions across many subevents.
- Some family names encode mixed capitalization, such as `UNC_M2M_BYPASS_M2M_Egress`, which may surprise tools that assume all-uppercase event family tokens.
- `Counter` constraints vary by unit and occasionally by family. The visible `UNC_M3UPI_AG1_BL_CRD_OCCUPANCY.*` entries use only counter `0`, unlike most other `M3UPI` entries using `0,1,2`.
- Deprecated events remain present and must not be silently removed by documentation or conversion tools unless the consuming policy explicitly filters them.
- Experimental events dominate this chunk. Treating experimental metadata as unsupported would hide most of the file's interconnect coverage.
- Ring direction and side naming is topology-sensitive. Public descriptions explain that left/right, up/down, even/odd, and clockwise/counter-clockwise relationships differ by ring side; summaries that collapse these names can mislead performance analysis.

## Unresolved Cross-Chunk References

- `UNC_M3UPI_M2_BL_CREDITS_EMPTY.IIO5_NCB` starts at line 6280 and is incomplete at line 6281; its remaining fields are visible only in the next chunk.
- The full `UNC_M3UPI_M2_BL_CREDITS_EMPTY` family is not complete here. Later entries include additional masks such as NCS and selected M2p BL credit variants, based on the immediate continuation visible past this range.
- The complete JSON array close and any additional units/families after early `M3UPI` are outside this chunk.
- The perf event generator, schema validation, generated C tables, and uncore PMU driver code that consume these descriptors are outside this source file.


### chunk_9f47a43004dd_0002 lines 6282-11954

# Chunk Research: chunk_9f47a43004dd_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json`
Line range: 6282-11954

## Scope

This chunk is a middle slice of the Cascade Lake X perf PMU event database for uncore interconnect events. The visible records are JSON objects for the `M3UPI` unit, which `tools/perf/pmu-events/jevents.py` maps to the Linux PMU name `uncore_m3upi`.

The range starts inside the object for `UNC_M3UPI_M2_BL_CREDITS_EMPTY.IIO5_NCB`: line 6281, containing its `BriefDescription`, is outside the requested range, while the rest of that object is visible. The range ends inside the object for `UNC_M3UPI_VN0_CREDITS_USED.NCS`: its `UMask`, `Unit`, and closing braces are after line 11954. Treat this report as describing the visible slice, not a standalone JSON document.

The chunk contains 520 visible `EventName` fields. All complete records with a visible `Unit` field use `M3UPI`; 496 visible records specify counters `0,1,2`, and 24 specify counter `0`. Most records are marked `Experimental: "1"` and `PerPkg: "1"`.

## APIs And Data Defined

This file defines data consumed by the perf PMU event generation pipeline, not C functions. Each JSON object describes one event alias that becomes a `struct pmu_event` entry in generated perf tables. The important fields visible here are:

- `EventName`: public perf event alias, later lowercased by `jevents.py`; examples include `UNC_M3UPI_RxC_ARB_LOST_VN0.AD_REQ`, `UNC_M3UPI_TxC_AD_ARB_FAIL.VN0_REQ`, and `UNC_M3UPI_UPI_PEER_AD_CREDITS_EMPTY.VN0_REQ`.
- `EventCode`: the base PMU event selector, converted into `event=<hex>` in generated event strings.
- `UMask`: optional unit mask, converted into `umask=<hex>` when nonzero.
- `Unit`: `M3UPI`, mapped by the generator to `uncore_m3upi`.
- `Counter`: counter constraints, mainly `0,1,2` with a small set of `0`-only events.
- `BriefDescription` and `PublicDescription`: short and long user-facing descriptions used by `perf list` and Python perf bindings.
- `PerPkg`: package-scoped aggregation flag in the generated `struct pmu_event`.
- `Experimental`: metadata used by the PMU events tooling and metric helpers to identify experimental events.

The visible event families are all `UNC_M3UPI_*` aliases. Major groups include:

- M2 and UPI-peer credit exhaustion: `UNC_M3UPI_M2_BL_CREDITS_EMPTY`, `UNC_M3UPI_UPI_PEER_AD_CREDITS_EMPTY`, and `UNC_M3UPI_UPI_PEER_BL_CREDITS_EMPTY`.
- Ring activity and backpressure: multi-slot receive, horizontal and vertical ring bounces, sink starvation, source throttling, vertical ring in-use events for AD/AK/BL/IV, and TxR horizontal/vertical insert, occupancy, full, non-empty, bypass, NACK, starvation, and ADS-used events.
- Receive C-box style pipeline events: arbitration lost, no AD request, no credit, collision, credit occupancy, non-empty cycles, flit generation/sent/not-sent/held, inserts, occupancy, packing misses, SMI3 prefetch, and VNA credit activity.
- Receive ring events: busy-starved, bypass, credit-starved, inserts, and occupancy.
- Transmit C-box queues and arbitration: AD/AK/BL flit queue inserts, occupancy, cycles non-empty, bypass, AD/BL arbitration failures, snoop filter groups, and speculative arbitration conditions.
- Explicit horizontal-credit stalls: `UNC_M3UPI_STALL_NO_TxR_HORZ_CRD_*` for AD/BL agent groups.
- VN0 credit-use accounting begins at the end of the chunk with `UNC_M3UPI_VN0_CREDITS_USED.NCB` and the partial `NCS` record.

## Control Flow

There is no executable control flow in this JSON chunk. Runtime behavior is indirect:

1. The perf build runs the PMU events generator over architecture JSON files.
2. `jevents.py` parses each object, lowercases `EventName`, maps `Unit: "M3UPI"` to `uncore_m3upi`, and builds event encoding strings from `EventCode` plus optional fields such as `UMask`.
3. Generated tables expose the events through APIs declared in `tools/perf/pmu-events/pmu-events.h`, including `pmu_events_table__for_each_event`, `pmu_events_table__find_event`, and `pmu_events_table__num_events`.
4. Perf commands such as `perf list` and event parsing code can resolve these aliases against actual uncore PMUs.

Bad data in this chunk changes later control flow by making an event unfindable, matching it to the wrong PMU, or programming a different hardware selector/mask than the alias name and description promise.

## State And Data Effects

The chunk has no mutable state and performs no direct hardware access. Its records describe hardware counter programming for the `uncore_m3upi` PMU:

- `EventCode` and `UMask` determine the values perf programs into PMU event select/config fields.
- `Counter` constrains which hardware counters can count an event.
- `PerPkg` marks these as package-level uncore events, affecting aggregation and display behavior.
- The AD/AK/BL/IV channel suffixes, VN0/VN1 suffixes, and REQ/RSP/SNP/WB/NCB/NCS message-class suffixes define how users select traffic classes and bottlenecks.
- Occupancy and cycles-non-empty events are state-duration counters; insert, flit, credit-used, collision, NACK, bypass, starvation, and arbitration-failure events are activity or condition counters.

Because this is performance-monitoring metadata, the data effects are observability-oriented. Incorrect definitions would not normally change kernel data structures directly, but they can produce misleading perf measurements or failed event setup.

## Dependencies

- The surrounding JSON array in `uncore-interconnect.json` must remain syntactically valid across chunk boundaries.
- `sources/linux/tools/perf/pmu-events/jevents.py` defines the field-to-generated-table mapping. In particular, `Unit` maps to a PMU name, `EventName` maps to `struct pmu_event.name`, descriptions map to `desc`/`long_desc`, `PerPkg` maps to `perpkg`, and `EventCode`/`UMask` map to the event encoding string.
- `sources/linux/tools/perf/pmu-events/pmu-events.h` declares the generated table structures and iteration/find APIs that expose these records.
- `sources/linux/tools/perf/tests/pmu-events.c` and parse-event tests exercise generated PMU event tables and alias lookup behavior.
- The actual availability of `uncore_m3upi` depends on the x86 uncore PMU driver and platform PMU discovery; this JSON only supplies model-specific aliases.
- Similar `M3UPI` definitions exist in neighboring Intel server model directories such as `skylakex`, so manual changes should be checked against shared naming and event-code conventions.

## Risks And Invariants

- The first and last records are partial in this chunk. Chunk-local validation must not treat the missing first `BriefDescription` line or missing final `UMask`/`Unit`/closing syntax as defects in the source file.
- Alias names, event codes, and masks must remain aligned. A copied `UMask` under the wrong suffix would compile and list correctly but count the wrong traffic class.
- `Unit: "M3UPI"` is the only link from these aliases to `uncore_m3upi`; changing it changes PMU matching.
- `Counter: "0"` events have stricter scheduling constraints than `Counter: "0,1,2"` events. Accidentally widening or narrowing this field can make perf accept impossible groups or reject valid ones.
- Several related records share an `EventCode` and differ only by `UMask`. Duplicate event codes are expected within a family and should not be flagged without comparing masks and suffix semantics.
- Some records have no visible `PublicDescription` or no `UMask`; this can be intentional for base events such as source-throttle style records, but it requires comparison with adjacent chunks or vendor source data before editing.
- The file uses long prose descriptions containing semicolon-separated generic and class-specific descriptions. Reformatting that changes escaping or punctuation can alter generated help text.
- These events are marked experimental. Metrics or documentation using them should account for potential instability in semantics or availability.

## Unresolved Cross-Chunk References

- Lines before 6282 contain the beginning of the `UNC_M3UPI_M2_BL_CREDITS_EMPTY` family, including the missing `BriefDescription` for the first visible object and earlier IIO masks.
- Lines after 11954 contain the remainder of `UNC_M3UPI_VN0_CREDITS_USED.NCS`, additional `VN0_CREDITS_USED` variants, later `M3UPI` records if any, and subsequent uncore-interconnect units.
- The full JSON array opening/closing and neighboring units such as earlier IRP records and later UBOX records are outside this chunk.
- Hardware-level meanings for some abbreviations are only inferable from descriptions here: AD/AK/BL/IV rings, VN0/VN1 virtual networks, REQ/RSP/SNP/WB/NCB/NCS classes, AG0/AG1 agent groups, and TxR/RxC/RxR internal queues need the vendor uncore documentation or adjacent generated data for authoritative expansion.
- Runtime validation of whether every alias can be scheduled on Cascade Lake X requires generated perf tables and an available matching uncore PMU, which are outside this data-only slice.


### chunk_dc5a93c7d666_0003 lines 11955-13859

# Chunk Research: chunk_dc5a93c7d666_0003

Source: `sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-interconnect.json`
Line range: 11955-13859

## Scope

This chunk is a data-only JSON section from the Cascade Lake X uncore interconnect PMU event table used by Linux `perf`. It contains event descriptor objects for Intel uncore units, not executable code. Each object maps a public event name to the low-level PMU selector fields that perf's pmu-events generation and runtime event lookup code can consume.

The line range starts inside the final fields of `UNC_M3UPI_VN0_CREDITS_USED.NCS` and then continues with complete event entries through the end of the JSON array. Visible event groups include:

- M3UPI virtual-network credit usage and no-credit counters for VN0 and VN1 message classes.
- One deprecated `UNC_NoUnit_TxC_BL.DRS_UPI` alias in the `M2M` unit.
- UPI link-level clocks, direct attempts, VNA flow queue credit state, M3 bypass/RxQ blocking, M3 credit return blocking, slot-2 request source, link power-state cycles, RxL and TxL header-match events, RxL and TxL FLIT events, buffer bypass/insert/occupancy events, and VNA credit-return events.
- Deprecated UPI aliases for old direct-attempt names, `*_FLITS.NULL`, `*_FLITS.PROT_HDR`, and legacy `*_HDR_MATCH.*` names.
- Final UBOX events for UBOX fixed clockticks, uncore message reception, lock/split-lock cycles, PHOLD cycles, RACU DRNG activity, and RACU requests.

## APIs

The API surface is the JSON schema expected by the Linux perf PMU event pipeline. The chunk exposes event descriptor fields rather than C functions:

- `EventName` is the user-facing perf event name, such as `UNC_UPI_RxL_FLITS.ALL_DATA` or `UNC_U_EVENT_MSG.MSI_RCVD`.
- `EventCode` provides the base hardware event selector.
- `UMask`, when present, selects a sub-event, message class, slot, opcode match mode, or condition bit.
- `Unit` names the uncore PMU block: `M3UPI`, `M2M`, `UPI`, or `UBOX`.
- `Counter` constrains supported counters: most M3UPI events use `0,1,2`, most UPI/M2M events use `0,1,2,3`, UBOX programmable events use `0,1`, and `UNC_U_CLOCKTICKS` uses `FIXED`.
- `PerPkg` marks events as package-scoped.
- `Experimental` marks many lower-level diagnostic events as less stable or less public.
- `Deprecated` marks old event names retained as compatibility aliases and often points users to a replacement in `BriefDescription`.
- `BriefDescription` and `PublicDescription` document perf-facing descriptions. Some experimental events have only terse names or brief descriptions.

Important event families and selector patterns visible in the chunk:

- `UNC_M3UPI_VN0_CREDITS_USED.*` uses event code `0x5C`; `UNC_M3UPI_VN1_CREDITS_USED.*` uses `0x5D`; `UNC_M3UPI_VN0_NO_CREDITS.*` uses `0x5E`; `UNC_M3UPI_VN1_NO_CREDITS.*` uses `0x5F`. Their masks identify message classes such as `REQ` (`0x1`), `SNP` (`0x2`), `RSP` (`0x4`), `WB` (`0x8`), `NCB` (`0x10`), and `NCS` (`0x20`).
- `UNC_UPI_DIRECT_ATTEMPTS.*` uses event code `0x12`; deprecated `D2K` and current `D2U` share mask `0x2`.
- `UNC_UPI_FLOWQ_NO_VNA_CRD.*` uses event code `0x18` with masks for AD, AK, and BL VNA credit-depth thresholds.
- `UNC_UPI_M3_BYP_BLOCKED.*`, `UNC_UPI_M3_RXQ_BLOCKED.*`, and `UNC_UPI_M3_CRD_RETURN_BLOCKED` describe M3 path backpressure or credit-return issues.
- `UNC_UPI_RxL_BASIC_HDR_MATCH.*` uses event code `0x5`; `UNC_UPI_TxL_BASIC_HDR_MATCH.*` uses event code `0x4`. Both families expose message-class matching and `_OPC` variants where opcode fields are encoded through the mask.
- `UNC_UPI_RxL_FLITS.*` uses event code `0x3`; `UNC_UPI_TxL_FLITS.*` uses event code `0x2`. Their masks combine slot-selection bits with data, null, idle, LLCRD, LLCTRL, and protocol-header classifications.
- `UNC_UPI_RxL_INSERTS.*`, `UNC_UPI_RxL_OCCUPANCY.*`, and `UNC_UPI_RxL_BYPASSED.*` use slot masks for receive-side buffer activity. `UNC_UPI_TxL_INSERTS`, `UNC_UPI_TxL_OCCUPANCY`, and `UNC_UPI_TxL_BYPASSED` are transmit-side aggregate events.
- `UNC_U_EVENT_MSG.*` uses UBOX event code `0x42` with masks for VLW, MSI, IPI, doorbell, and interrupt-priority message categories.

## Control Flow

There is no runtime control flow in this chunk. The effective ordering is declarative and grouped by unit and event family:

1. Finish the visible tail of an M3UPI VN0 credit-used event and then define remaining VN0/VN1 credit-used and no-credit variants.
2. Carry a deprecated no-unit/M2M alias that redirects users to a newer M2M transmit-credit event outside this line range.
3. Define UPI base clocks, direct routing attempts, flow-queue credit conditions, M3 bypass/RxQ blocking, power-management state counters, and request source classification.
4. Define receive-link UPI events before transmit-link UPI events: basic header matching, FLIT classification, buffer insert/occupancy/bypass, and deprecated compatibility aliases.
5. End with UPI transmit queue and VNA credit-return events.
6. Close the file with UBOX clock, message, lock, PHOLD, DRNG, and RACU request events.

Consumer code will parse this JSON as event metadata and translate a requested `EventName` into unit, event code, mask, counter restrictions, and descriptive metadata. This chunk itself does not perform lookup, validation, scheduling, or counter programming.

## State

The chunk describes hardware state that can be counted by uncore PMU counters, but it stores no software state. State categories represented by the event metadata include:

- Credit allocation state: VN0/VN1 credit use and no-credit cycles in M3UPI, VNA credit availability in UPI flow queues, consumed receive credits for VN0/VN1/VNA, and VNA credit returns pending or blocked.
- Link traffic state: UPI receive/transmit FLIT classes, protocol headers, null/idle FLITs, LLCRD/LLCTRL traffic, data/non-data traffic, and per-slot activity.
- Routing and bypass state: direct data-response attempts, M3 bypass blockage reasons, RxQ blockage reasons, slot bypass paths, receive-buffer bypass, and transmit-buffer bypass.
- Queue state: receive-link inserts and occupancy by slot, transmit flit-buffer allocations, transmit occupancy, and derived lifetime/occupancy measurements described in public text.
- Link power state: L1, L0, L0p, PHY init cycles, L1 request/nack events, and TxL0p active clock-source subconditions.
- Header classification state: receive and transmit basic-header matches for NCB, NCS, REQ, SNP, response data/no-data, conflict/invalid responses, writeback, and opcode-filtered variants.
- UBOX package state: UBOX fixed clockticks, received interrupt/message classes, IDI lock/split-lock starts, PHOLD assert-to-ack cycles, DRNG-related RACU activity, and outstanding RACU register requests.

Most state is package-scoped through `PerPkg: "1"`. Counter width, overflow behavior, multiplexing, and unit instance enumeration are not described here; those are supplied by perf's uncore PMU implementation and generated event tables.

## Dependencies

This chunk depends on the surrounding perf PMU event infrastructure and adjacent data:

- The JSON array and object boundary context begins before line 11955. The first visible fields are only the `UMask` and `Unit` tail of a preceding M3UPI event.
- The file is consumed by Linux `tools/perf/pmu-events` tooling, which validates the JSON schema and generates compact event tables for perf. The chunk assumes those tools understand string-valued numeric fields such as `EventCode`, `UMask`, `Counter`, `PerPkg`, `Experimental`, and `Deprecated`.
- Event semantics depend on Intel Cascade Lake X uncore PMU definitions. The file records selector encodings and descriptions, but hardware-specific details such as exact counter width, unit instance mapping, edge/threshold behavior, and any errata are outside the chunk.
- Deprecated aliases depend on replacement events elsewhere in this file or related Cascade Lake X event files, including `UNC_M2M_TxC_BL.DRS_UPI`, `UNC_UPI_DIRECT_ATTEMPTS.D2U`, `UNC_UPI_*_BASIC_HDR_MATCH.*`, and `UNC_UPI_*_FLITS.PROTHDR`/`ALL_NULL`.
- UPI receive and transmit families intentionally mirror each other with different event codes. Tooling or documentation that summarizes them should preserve the Rx/Tx event-code distinction instead of merging by suffix alone.

## Risks

- The line range begins inside an object, so any chunk-local parser would fail unless it reconstructs context from the previous lines. Research or merge code must treat line 11955 as a partial boundary, not a standalone JSON object start.
- Deprecated event names share selector encodings with replacements in several cases. A merged report should distinguish compatibility aliases from preferred public names to avoid double-counting the apparent API surface.
- Some descriptions appear inconsistent or terse. For example, some M3UPI `BriefDescription` suffixes mention WB/NCB/RSP in ways that do not perfectly align with their event-name suffixes, and many experimental UPI events use only the event name as the brief description.
- Several masks encode compound match behavior, especially `_OPC` header-match masks such as `0x108`, `0x10a`, `0x10c`, `0x10d`, `0x10e`, `0x10f`, `0x12a`, and `0x1aa`. Consumers must preserve these as hardware encodings rather than interpreting them as simple independent bit flags.
- FLIT event masks combine slot and type dimensions. For example, aggregate masks such as `ALL_DATA`, `ALL_NULL`, and `NON_DATA` are not simple aliases for a single class bit; downstream explanations should avoid reducing them to one slot or one packet class.
- Experimental markers dominate many diagnostic events. User-facing tooling may hide, warn on, or treat these differently depending on perf policy.
- Per-package uncore events may behave differently from per-core PMU events with respect to aggregation and socket topology. Any higher-level metric must account for package scope and UPI link instances.

## Unresolved Cross-Chunk References

- `UNC_M3UPI_VN0_CREDITS_USED.NCS` starts before line 11955. This chunk sees only its `UMask: "0x20"` and `Unit: "M3UPI"` tail; its name, event code, counter list, descriptions, and flags are in the previous chunk.
- The M3UPI VN0 credit-used family also includes `UNC_M3UPI_VN0_CREDITS_USED.NCB` before this chunk. The visible VN0 credit-used set is incomplete unless adjacent chunk data is included.
- The deprecated `UNC_NoUnit_TxC_BL.DRS_UPI` entry points to `UNC_M2M_TxC_BL.DRS_UPI`, which is not visible in this range.
- Deprecated UPI receive/transmit header-match entries point to `UNC_UPI_RxL_BASIC_HDR_MATCH.*` or `UNC_UPI_TxL_BASIC_HDR_MATCH.*` replacements. Most replacements are visible in this chunk, but the full deprecation policy and any older names outside the visible suffix set require whole-file context.
- Deprecated `UNC_UPI_RxL_FLITS.NULL`, `UNC_UPI_TxL_FLITS.NULL`, `UNC_UPI_RxL_FLITS.PROT_HDR`, and `UNC_UPI_TxL_FLITS.PROT_HDR` point to replacement `ALL_NULL` or `PROTHDR` names visible nearby, but any consumer compatibility handling is implemented outside this JSON.
- This chunk ends at the file's closing `]`, so there is no next-chunk continuation. Whole-file analysis still needs earlier chunks for the file opening array, prior units, and the complete event-family context leading into M3UPI line 11955.

