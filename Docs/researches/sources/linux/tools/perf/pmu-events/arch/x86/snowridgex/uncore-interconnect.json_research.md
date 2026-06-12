# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-interconnect.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a7c5a8d20a7a_0001: lines 1-6248
- chunk_8f3291e49f42_0002: lines 6249-7419

## Synthesized Findings

### chunk_a7c5a8d20a7a_0001 lines 1-6248

# Chunk Research: chunk_a7c5a8d20a7a_0001

Source: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-interconnect.json`
Line range: 1-6248

## Scope And Role

This chunk is the opening and largest portion of the Snow Ridge X uncore interconnect PMU event table. It is declarative JSON data consumed by Linux `tools/perf/pmu-events`, not executable code. Each object describes one named perf event and the hardware selector metadata needed to program the associated uncore PMU.

Lines 1-6248 begin at the JSON array opener and contain 598 visible `EventName` fields. Of those, 73 complete descriptors belong to the `IRP` unit and 524 complete descriptors belong to the `M2M` unit before the chunk boundary. The final visible `EventName`, `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0`, is only partially present because the chunk ends at its `PublicDescription`; its `UMask`, `Unit`, object close, and family continuation are in the next chunk.

## APIs And Data Contracts

The API surface is the perf PMU event descriptor schema:

- `EventName` is the symbolic event alias exposed to perf users, such as `UNC_I_CLOCKTICKS`, `UNC_I_COHERENT_OPS.RFO`, or `UNC_M2M_TxR_HORZ_OCCUPANCY.BL_CRD`.
- `Unit` maps the descriptor to an uncore PMU block. This chunk covers `IRP` and `M2M`; later lines outside this range add `UBOX`.
- `EventCode` is the hardware event select value, represented as a hex string.
- `UMask` is the subevent selector mask. Most multi-entry families share an `EventCode` and distinguish subevents by `UMask`.
- `Counter` constrains usable counters. All visible `IRP` entries use `0,1`; visible `M2M` entries use `0,1,2,3`, including the partial boundary object's `Counter` field.
- `PerPkg: "1"` marks package-scoped uncore events.
- `BriefDescription` and optional `PublicDescription` provide perf help text. Some events have only terse internal-looking descriptions; others explain queue, credit, ring, or transaction semantics.
- `Experimental: "1"` appears on 584 visible lines in this range and covers most descriptors. Some stable-looking events omit it, including several basic IRP counters.

No derived metric fields are present in this chunk. There are no `MetricName`, `MetricExpr`, `ScaleUnit`, `MSRIndex`, `MSRValue`, `Filter`, or edge/invert flags visible here. No `Deprecated` fields appear in lines 1-6248.

## Event Families Covered

### IRP Events, Lines 1-729

The `UNC_I_*` records describe inbound request pipeline and I/O request path behavior:

- Total cache/request occupancy: `UNC_I_CACHE_TOTAL_OCCUPANCY.*` splits any-source, snoop, and coherent-memory traffic.
- Clock and queue pressure: `UNC_I_CLOCKTICKS`, `UNC_I_FAF_FULL`, `UNC_I_FAF_INSERTS`, `UNC_I_FAF_OCCUPANCY`, `UNC_I_FAF_TRANSACTIONS`, and `UNC_I_IRP_ALL.*`.
- Coherent operations: `UNC_I_COHERENT_OPS.*` covers CLFLUSH, PCI-to-modified, RFO, and WbMtoI classes.
- Miscellaneous fast/slow path state: `UNC_I_MISC0.*` and `UNC_I_MISC1.*` expose fast requests/rejects/transfers, secondary inserts, prefetch ack hints, lost forwards, and slow state handling.
- Peer-to-peer traffic: `UNC_I_P2P_INSERTS`, `UNC_I_P2P_OCCUPANCY`, and `UNC_I_P2P_TRANSACTIONS.*` split completions, local/remote traffic, target matches, messages, reads, and writes.
- Snoop and transaction classes: `UNC_I_SNOOP_RESP.*` covers hit/miss/snoop response variants; `UNC_I_TRANSACTIONS.*` covers atomic, other, write, and write-prefetch transactions.
- Transmit-side queues and stalls: `UNC_I_TxC_*`, `UNC_I_TxR2_*`, and `UNC_I_TxS_*` describe BL/AK transmit cache inserts, occupancy/full cycles, AD/BL credit stalls, outbound data inserts, and outbound request occupancy.

### M2M Events, Lines 730-6248

The `UNC_M2M_*` records dominate this chunk and describe Common Mesh Stop / mesh-to-memory interconnect behavior:

- Agent credit acquisition and occupancy: `AG0`/`AG1`, `AD`/`BL`, `CRD_ACQUIRED`, and `CRD_OCCUPANCY` families enumerate target groups. Target-group suffixes are not strictly lexical in file order; for example `TGR10` can appear before `TGR8` and `TGR9`.
- Bypass and direct routing state: `BYPASS_M2M_EGRESS`, `BYPASS_M2M_INGRESS`, and `DIRECT2CORE_*` families expose bypass attempts, overrides, and direct-to-core not-taken reasons.
- Distress, ordering, and external signals: `DISTRESS_ASSERTED.*`, `EGRESS_ORDERING.*`, `MISC_EXTERNAL.*`, and `PKT_MATCH.*` encode M2M-level flow-control and packet-matching conditions.
- Ring utilization and blockage: `HORZ_RING_*_IN_USE`, `VERT_RING_*_IN_USE` later in the full file, `RING_BOUNCES_*`, `RING_SINK_STARVED_*`, and `RING_SRC_THRTL` split AD, AK, AKC, BL, IV, and TGC traffic over horizontal/vertical ring directions and even/odd sides.
- Memory channel traffic: `IMC_READS.*`, `IMC_WRITES.*`, `RPQ_NO_REG_CRD.*`, `RPQ_NO_SPEC_CRD.*`, and related queue-credit events expose read/write and queue credit pressure by channel or traffic class.
- Prefetch CAM state: `PREFCAM_*` families cover full/non-empty cycles, inserts, occupancy, deallocations, demand drops/merge/no-merge outcomes, response misses, CIS drops, and detailed per-channel drop reasons.
- Receive-side state: `RxC_*`, `RxR_BUSY_STARVED.*`, `RxR_BYPASS.*`, `RxR_CRD_STARVED.*`, `RxR_INSERTS.*`, and `RxR_OCCUPANCY.*` describe receive cache/router fullness, occupancy, inserts, bypasses, and credit starvation by traffic type.
- Stall and target credits: `STALL0_NO_TxR_HORZ_CRD_*`, `STALL1_NO_TxR_HORZ_CRD_*`, `TGR_AD_CREDITS`, and `TGR_BL_CREDITS` report horizontal transmit-router credit stalls and target-group credit status.
- Tracker and transmit-cache state: `TRACKER_*`, `TxC_AD_*`, `TxC_AK*`, and `TxC_BL*` cover tracker full/non-empty/occupancy/inserts, AD/AK/AKC/BL transmit cache credits, full/non-empty cycles, inserts, no-credit cycles, and stalled cycles.
- Transmit-router state: `TxR_HORZ_*` families cover horizontal ads-used, bypass, full/non-empty cycles, inserts, nacks, occupancy, and starvation. `TxR_VERT_*` begins vertical ads-used, bypass, full/non-empty cycles, and inserts families; it continues past the chunk boundary.

## Control Flow Implied By The Data

There is no local control flow. Runtime behavior is data-driven by external perf tooling:

1. The PMU event generator parses the complete JSON array for the Snow Ridge X architecture.
2. It converts each descriptor into generated event tables keyed by `EventName` and grouped by `Unit`.
3. When a perf user requests a named event, perf resolves `EventCode`, `UMask`, `Unit`, and flags into the hardware config accepted by the matching uncore PMU driver.
4. Counter scheduling must honor the `Counter` list; invalid counter selection can cause scheduling conflicts or event rejection.
5. `PerPkg` controls package-level uncore scoping and aggregation rather than per-core/per-thread measurement.
6. `Experimental` affects documentation and event maturity expectations, but the descriptor still exists as a selectable event unless filtered by tooling policy.

## State Represented

This chunk models hardware performance state rather than mutable software state:

- IRP state: outstanding coherent-memory reads/writes, FAF occupancy/inserts, peer-to-peer requests, coherent operation classes, snoop responses, write/atomic transaction classes, outbound requests, and IRP transmit queue stalls.
- M2M state: CMS agent credit pressure, target-group AD/BL credit usage, bypass routing, direct-to-core decisions, memory channel reads/writes, prefetch CAM pressure, receive cache/router occupancy, horizontal and vertical ring pressure, transmit cache occupancy, transmit-router nacks/starvation, and no-credit stall reasons.
- Metadata state: package scope, counter constraints, experimental classification, event-code/mask mappings, and descriptive text used by perf documentation/help output.

## Dependencies And Integration Points

- The file depends on the implicit `tools/perf/pmu-events` JSON schema and on generator code elsewhere in the Linux source tree.
- Hardware meanings depend on Intel Snow Ridge uncore PMU documentation and on the Linux perf uncore PMU drivers that interpret the `IRP` and `M2M` units.
- Other JSON files in the same architecture directory provide additional PMU event domains. This file is one input to a larger generated event table for `snowridgex`.
- Many families share a single `EventCode` across multiple subevents. Consumers must preserve `UMask` and should not deduplicate by event code or family prefix alone.
- The full file is required for valid JSON parsing. Lines 1-6248 alone are not a standalone JSON document because the file continues through line 7419.

## Risks And Edge Cases

- The chunk ends in the middle of `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0`. Chunk-level tools must not treat the last visible record as complete; `UMask` and `Unit` are outside the requested range.
- Because the boundary object lacks its closing fields in this chunk, unit counts based only on visible `Unit` lines report 524 complete `M2M` unit assignments, while visible `EventName` lines show 525 `M2M` names.
- `EventCode`, `UMask`, `Counter`, `PerPkg`, and flags are strings, not numeric JSON values. Consumers need schema-aware parsing.
- Most entries are experimental. Filtering out experimental records would remove nearly all coverage from this chunk.
- Descriptions are highly repetitive and sometimes terse or internally named, increasing the risk of copy/paste mistakes that schema validation will not catch.
- Event family ordering is hardware/logical rather than pure lexical order; scripts that infer ranges from sorted suffixes can mishandle groups such as `TGR10`, `TGR8`, `TGR9`.
- Mixed naming conventions appear in event names, including camel-case fragments such as `BYPASS_M2M_EGRESS` descriptions derived from `BYPASS_M2M_Egress` wording, `RxC`, `TxR`, `AKC`, and suffixed `_1` families.
- Ring direction, agent, channel, and traffic-class suffixes carry topology-specific meaning. Collapsing suffixes like `AD_AG0`, `BL_UNCRD`, `DN_EVEN`, or `CMS1` would lose important measurement semantics.

## Unresolved Cross-Chunk References

- `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0` starts in this chunk and is completed on lines 6249-6251 in the next chunk.
- The rest of the `UNC_M2M_TxR_VERT_INSERTS0` family, including `BL_AG1` and `IV_AG0`, continues after line 6248.
- Additional `M2M` vertical transmit-router, vertical ring, write-tracker, and later `UBOX` families are outside this chunk.
- The closing JSON array and full-file validity can only be verified with the remaining chunk covering lines 6249-7419.


### chunk_8f3291e49f42_0002 lines 6249-7419

# Chunk Research: chunk_8f3291e49f42_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-interconnect.json`
Line range: 6249-7419

## Scope and Structure

This chunk is the tail portion of a Linux `perf` PMU event JSON file for the Snow Ridge X uncore interconnect events. The file is declarative data consumed by the perf `pmu-events`/`jevents` generation path, not executable code. It contains JSON objects describing symbolic event aliases, raw event codes, unit masks, counter constraints, package scoping, and user-facing descriptions.

The requested line range begins inside an event object started in the previous chunk. Lines 6249-6251 only provide the tail fields for `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0`: `UMask` `0x4`, `Unit` `M2M`, and the object close. From line 6252 through line 7418, this chunk contains 111 complete event objects. Line 7419 closes the top-level JSON array, making this chunk the end of the source file.

## APIs and Data Contract

The visible schema follows the perf PMU event JSON contract:

- `EventName` is the symbolic perf alias, for example `UNC_M2M_TxR_VERT_NACK0.AD_AG0` or `UNC_U_EVENT_MSG.MSI_RCVD`.
- `EventCode` is the raw PMU event select value, encoded as a hex string.
- `UMask` is present for most events and selects a subevent within the event code. Some events, such as `UNC_U_CLOCKTICKS`, `UNC_U_LOCK_CYCLES`, and `UNC_U_RACU_REQUESTS`, do not carry `UMask` in this chunk.
- `Counter` constrains usable counters. M2M events generally use `0,1,2,3`; UBOX programmable events use `0,1`; `UNC_U_CLOCKTICKS` uses the `FIXED` counter.
- `Unit` binds the event to the PMU unit. This chunk has 86 visible `M2M` unit entries and 26 visible `UBOX` unit entries, including the partial M2M object tail at the start.
- `PerPkg` is consistently `1`, indicating package-level uncore event scope.
- `Experimental` is present on most programmable events, but not on the fixed UBOX clockticks event.
- `BriefDescription` is always present for complete objects. `PublicDescription` is present for many descriptive M2M vertical ring/egress events and selected UBOX message/control events, but is omitted for many compact WPQ/write-tracker/M2U/RACU DRNG entries.

Consumers are expected to parse this data as part of the complete JSON array and generate perf alias tables. The public API exposed to users is the event alias string accepted by perf, backed by generated mappings from the JSON fields.

## Event Families in This Chunk

The M2M portion continues vertical common mesh stop and memory-to-memory interconnect events:

- `UNC_M2M_TxR_VERT_INSERTS0/1`: vertical egress allocation events for BL, IV, and AKC agents. The range starts with the tail of `BL_AG0`, then complete entries for `BL_AG1`, `IV_AG0`, `AKC_AG0`, and `AKC_AG1`.
- `UNC_M2M_TxR_VERT_NACK0/1`: vertical egress NACK counters for AD, AK, BL, IV, and AKC variants. These use event codes `0x98` and `0x99`.
- `UNC_M2M_TxR_VERT_OCCUPANCY0/1`: vertical egress occupancy counters for AD, AK, BL, IV, and AKC variants. These use event codes `0x90` and `0x91`.
- `UNC_M2M_TxR_VERT_STARVED0/1`: injection starvation counters for the same vertical egress domain. Most use ring or agent suffixes; one entry is named `UNC_M2M_TxR_VERT_STARVED1.TGC`.
- `UNC_M2M_VERT_RING_*_IN_USE`: vertical ring in-use counters for AD, AKC, AK, BL, IV, and TGC rings. AD/AKC/AK/BL/TGC split into up/down and even/odd ring variants; IV only has `DN` and `UP`.
- `UNC_M2M_WPQ_*`: write-pending queue flush and credit-cycle events for channels 0-2, covering regular and special credits.
- `UNC_M2M_WR_TRACKER_*`: write tracker fullness, insert, non-empty, occupancy, non-posted, and posted events for channel, mirror, non-target mirror, and power mirror variants.

The UBOX portion starts at line 7156 and covers:

- `UNC_U_CLOCKTICKS`, a fixed-counter UBOX clock tick event with `EventCode` `0xff`.
- `UNC_U_EVENT_MSG.*`, message receive events for doorbell, interrupt, IPI, MSI, and VLW with shared event code `0x42`.
- `UNC_U_LOCK_CYCLES`, IDI lock/split-lock cycle tracking.
- `UNC_U_M2U_MISC1/2/3.*`, M2M-to-UBOX credit, empty/full, and cycle status events.
- `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`, PHOLD timing.
- `UNC_U_RACU_DRNG.*`, DRNG requests for prefetch buffer empty, RDRAND, and RDSEED.
- `UNC_U_RACU_REQUESTS`, outstanding RACU register request tracking.

## Control Flow

There is no runtime control flow in this source chunk. The effective build-time flow is external:

1. The perf `jevents` tool discovers JSON files below `tools/perf/pmu-events/arch/x86`.
2. It parses the complete JSON array, including this chunk's event objects.
3. It turns each object into generated C PMU event table entries.
4. At perf runtime, CPU mapping selects the generated Snow Ridge X event table and exposes these event aliases for commands such as `perf stat -e <EventName>`.

Within the data itself, ordering is meaningful for maintainability and generated output stability. Events are grouped by PMU unit and event family: M2M vertical egress events, M2M vertical ring usage, M2M WPQ/write-tracker events, then UBOX events. No object in this chunk references another object directly.

## State and Invariants

State is encoded entirely in static JSON fields. Important invariants visible in this range:

- Complete objects have stable string-valued numeric fields rather than numeric JSON values, matching the surrounding PMU event style.
- M2M programmable events use `Counter` `0,1,2,3` and `Unit` `M2M`.
- UBOX programmable events use `Counter` `0,1` and `Unit` `UBOX`; the UBOX clockticks event is the visible fixed-counter exception.
- `PerPkg` is consistently enabled.
- Repeated `EventCode` values are intentionally disambiguated by different `UMask` values and `EventName` suffixes.
- Several groups encode bitmask progression in `UMask`: for example agent/ring variants use `0x1`, `0x2`, `0x4`, `0x8`, `0x10`, `0x20`, `0x40`, and sometimes `0x80`.
- Line 7419 closes the top-level JSON array, so any later append must add a comma before this final bracket and preserve valid JSON.

## Dependencies and Integration

This file depends on Linux perf's PMU event JSON loader/generator rather than application code in this repository. The integration points are:

- `tools/perf/pmu-events/README` describes the `jevents` tool that locates `arch/<arch>` JSON files and generates `pmu-events.c`.
- The x86 mapfile for Snow Ridge X must map matching CPUs to this directory for these aliases to be available at runtime.
- The generated perf PMU table depends on JSON validity, required field names, and uniqueness of event aliases within the selected table.
- The hardware-facing dependency is Intel Snow Ridge X uncore PMU semantics for `M2M` and `UBOX` units. The JSON does not validate whether descriptions, masks, and event codes match silicon documentation.

## Risks and Edge Cases

- The requested range starts mid-object. A chunk merge must include the previous chunk to recover the full `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0` record, including its description, counter, event code, and event name.
- `UNC_M2M_TxR_VERT_STARVED1.TGC` has `BriefDescription` and `PublicDescription` text saying `AKC - Agent 0`; the event name suffix says `TGC`. This may be intentional reuse or a copy/paste description mismatch.
- `UNC_M2M_TxR_VERT_INSERTS1.AKC_AG1` and `UNC_M2M_TxR_VERT_OCCUPANCY1.AKC_AG1` descriptions mention "Agent 0 destined for the AK ring" despite `AG1` in the event name and `AKC` in the brief description. These are visible consistency risks for users relying on descriptions.
- The vertical ring public descriptions repeatedly use topology text mentioning "JKT" and CBo examples. That may be inherited wording and should be validated against Snow Ridge X if accuracy matters.
- Some complete events have no `PublicDescription`; generated aliases may still work, but perf help output will be less descriptive.
- Repeated brief descriptions such as generic "Write Tracker Occupancy" for `MIRR_NONTGR` and `MIRR_PWR` rely on the event name for specificity.
- The final JSON array close appears in this chunk. Any automated chunk merger or editor must not duplicate or drop the closing bracket.

## Unresolved Cross-Chunk References

- The first visible lines are the closing fields of an event started before line 6249. Full analysis of `UNC_M2M_TxR_VERT_INSERTS0.BL_AG0` requires the previous chunk.
- Earlier chunks likely contain the start of the M2M file and preceding event families, including the rest of `UNC_M2M_TxR_VERT_INSERTS0` and non-vertical M2M events. Whole-file summaries should reconcile naming and mask patterns across those chunks.
- External validation of event code and mask correctness requires Intel uncore PMU documentation or adjacent generated perf tables; this chunk alone only shows the declared values.
- Runtime availability depends on the Snow Ridge X mapfile entry and perf build generation, which are outside this source range.

