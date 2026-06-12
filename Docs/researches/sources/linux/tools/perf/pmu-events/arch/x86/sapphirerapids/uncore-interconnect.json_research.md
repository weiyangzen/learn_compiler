# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6a977c7a135c_0001: lines 1-6509
- chunk_950ca266533c_0002: lines 6510-7626

## Synthesized Findings

### chunk_6a977c7a135c_0001 lines 1-6509

# Chunk Research: chunk_6a977c7a135c_0001

Source: `sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json`
Line range: 1-6509

## Scope

This chunk is the first large portion of the Sapphire Rapids x86 perf PMU event table for uncore interconnect hardware. The source is a JSON array of event descriptor objects consumed by perf's PMU event generation path, not executable C code. Lines 1-6505 contain 620 complete event objects; lines 6506-6509 begin the next object, `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB`, but the object's `EventName`, `UMask`, `Unit`, closing brace, and following entries continue after this chunk.

The complete records in this range cover five uncore PMU units:

- `IRP`: 54 events for IIO request path/cache, FAF, snoop responses, transactions, and transmit queues.
- `M2M`: 186 events for mesh-to-memory clocks, direct-to-core/direct-to-UPI behavior, directory lookup/update state transitions, IMC read/write breakdowns, prefetch CAM, trackers, tags, target credits, and WPQ pressure.
- `M3UPI`: 324 events and the largest visible family, covering CHA credits, direct sends, arbiter/bypass/credit/flow queues, RxC/TxC/TxR/TxS behavior, UPI/link-facing queues, writeback occupancy comparisons, and XPT prefetch losses.
- `MDF`: 14 events for CRS transmit request inserts, V-EMIB/SBO bounce cycles, and distress-signal assertion.
- `UPI`: 42 complete events for UPI clocks, direct packet attempts, VNA flow-queue credits, link power states, M3 bypass/RxQ blocking, request slot 2 classes, and receive-lane flit types.

## APIs And Data Contracts

Each complete object is a perf event descriptor with the common schema keys `EventName`, `EventCode`, `BriefDescription`, `Counter`, `PerPkg`, and `Unit`. Most also carry `UMask`; many carry `PublicDescription`; most are marked `"Experimental": "1"`.

The event descriptor fields are interpreted by `tools/perf/pmu-events/jevents.py`:

- `Unit` selects the PMU namespace. For these non-core units, `jevents.py` maps values such as `IRP`, `M2M`, `M3UPI`, `MDF`, and `UPI` to perf PMU names of the form `uncore_<unit-lowercase>`.
- `EventName` becomes the lower-case perf event name.
- `EventCode` becomes the base `event=` selector. Several event families intentionally share one event code and differ by masks.
- `UMask` maps to `umask=` when nonzero.
- `PortMask` maps to `ch_mask=` and `FCMask` maps to `fc_mask=` when nonzero. In this chunk, 15 complete records include both keys, but all visible values are `0x00000000`, so they are metadata-preserving no-ops for generated config strings.
- `BriefDescription` and `PublicDescription` become short and long descriptions.
- `PerPkg` is always `"1"` in the complete objects here, indicating package-scope aggregation for these uncore events.
- `Counter` constrains legal programmable counters. Visible values are `0`, `0,1`, `0,1,2`, and `0,1,2,3`.

There are no metric descriptors in this chunk: no `MetricName`, `MetricExpr`, `MetricGroup`, or `ScaleUnit` keys appear in lines 1-6509. The chunk provides raw event definitions only.

## Control Flow

The file itself has no runtime branches or functions. The effective control flow is data-driven:

1. The perf PMU event build tooling parses this JSON array as part of the Sapphire Rapids event map.
2. For each event object, `jevents.py` canonicalizes the event code and optional masks into a perf config string.
3. The generated PMU event table exposes names and descriptions to `perf list` and allows users to request events by name.
4. At measurement time, the perf uncore PMU driver programs the selected uncore unit and counter using the generated `event=`, `umask=`, and optional filter fields.

Within this chunk the event ordering is organized by hardware block and event family rather than by one global numeric event code. Related entries commonly share an `EventCode` and use different `UMask` values for subevents. Examples include `UNC_I_SNOOP_RESP.*` sharing `IRP` event code `0x12`, `UNC_M2M_IMC_READS.*` sharing `M2M` event code `0x24`, `UNC_M2M_IMC_WRITES.*` sharing `M2M` event code `0x25`, and many `UNC_M3UPI_*` families sharing an event code with per-subevent masks.

## State And Data Shape

The persistent "state" encoded by this chunk is the event catalog for Sapphire Rapids uncore interconnect PMUs. Important state dimensions are:

- Hardware unit state: `Unit` partitions events across `IRP`, `M2M`, `M3UPI`, `MDF`, and `UPI`.
- Counter availability: `IRP` events use counters `0,1`; most `M2M`, `MDF`, and `UPI` events use counters `0,1,2,3`; many `M3UPI` events are restricted to counter `0`; some M3UPI groups use `0,1,2` or `0,1,2,3`.
- Package aggregation: all complete records specify `PerPkg: "1"`.
- Experimental exposure: 597 of the 620 complete records are marked experimental. The 23 unmarked events include primary clocktick and a small number of more stable top-level events.
- Event-code reuse: there are 95 unique event-code values across the 620 complete records. Reuse is expected because masks select subevents.
- Optional descriptions: 354 complete records include `PublicDescription`; the rest rely on `BriefDescription` only, and in many experimental records the brief description is just the event name.

The chunk starts at the opening `[` of the JSON array and covers complete object boundaries until `UNC_UPI_RxL_ANY_FLITS.SLOT2` closes at line 6505. The next object starts at line 6506, so consumers must parse the full file rather than this chunk alone.

## Event Families

### IRP, Lines 2-528

The `IRP` records define request-path occupancy, clockticks, FAF events, IRP all-insert counts, miscellaneous timeout/slow-path events, snoop response classes, inbound write-prefetch transactions, TxC egress allocation/full/occupancy events, TxR2 stall credit cycles, and TxS outbound data/request events.

Key patterns:

- Occupancy and insert events are paired in several places, allowing average occupancy/latency derivations outside this raw event file.
- `UNC_I_MISC0.*`, `UNC_I_MISC1.*`, and `UNC_I_SNOOP_RESP.*` are mask families with shared event codes and different `UMask` filters.
- Several IRP events are experimental and have terse descriptions, so their precise semantics must be validated against hardware documentation or adjacent generated event metadata.

### M2M, Lines 529-2420

The `M2M` records cover mesh-to-memory behavior. The visible families include:

- Clockticks: `UNC_M2M_CLOCKTICKS` and `UNC_M2M_CMS_CLOCKTICKS`.
- Direct routing: direct-to-core and direct-to-UPI attempts, override cases, not-taken reasons, and directory-state constraints.
- Directory state: hit, miss, lookup, and update events with clean/dirty and A/I/P/S state variants.
- IMC traffic: large `UNC_M2M_IMC_READS.*` and `UNC_M2M_IMC_WRITES.*` groups split by channel, traffic type, DDR/PMM/NM targets, full/partial writes, ISOCH, TGR source, and other filters.
- Prefetch CAM and response behavior: demand drops, merges/no-merges, inserts, occupancy, response misses, and RxC dealloc/occupancy.
- Trackers, write queues, tags, and credits: tracker insert/occupancy, write tracker posted/nonposted events, WPQ flush and credit pressure, tag hit/miss, and TGR AD/BL credits.

The largest event-code mask families in this chunk are in this block: `UNC_M2M_IMC_WRITES.*` has 35 complete variants at event code `0x25`, `UNC_M2M_IMC_READS.*` has 27 variants at event code `0x24`, and `UNC_M2M_DIRECTORY_UPDATE.*` has 21 variants at event code `0x21`.

### M3UPI, Lines 2421-5928

`M3UPI` is the largest section in this chunk. It describes events at the mesh-to-UPI interface, including CHA credit-empty signals, M2/M3 ingress and egress pressure, receive and transmit credit accounting, flow queues, direct send behavior, arbitration, UPI-facing lanes, virtual networks, and XPT prefetch losses.

The section uses many repeated hardware concepts:

- Message classes such as AD, AK, AKC, BL, IV, DRS, NCB, NCS, VNA, WB, REQ, RSP, and SNP.
- Virtual network and slot qualifiers such as `VN0`, `VN1`, `S0`, `S1`, and `S2`.
- Credit and occupancy views such as `CREDITS_EMPTY`, `CRD_OCC`, `FLOWQ`, `FULL`, `EMPTY`, `INSERTS`, and `OCCUPANCY`.
- Arbitration and bypass outcomes such as failed arbitration, bypass, lost arbitration, lost old, and queue-full loss.

Many `M3UPI` records are restricted to `Counter: "0"`, which is a practical scheduling constraint for perf event grouping. Combining several counter-0-only events from this family in one group may fail or require multiplexing.

### MDF, Lines 5929-6083

The `MDF` records are a compact set for mesh data fabric/SBO behavior. They include CRS TxR insert filters for AD bounceable, AD credited, AK, AKC, BL bounceable, BL credited, and IV; CRS TxR vertical bounce cycles for AD, AK, AKC, BL, and IV; and fast/distress assertion cycles for AD and BL credit conditions.

All complete MDF records are experimental, package-scoped, and use counters `0,1,2,3`.

### UPI, Lines 6084-6505 Complete Plus Partial Start At 6506

The complete `UPI` records in this chunk begin with `UNC_UPI_CLOCKTICKS`, direct packet attempt filters, VNA-flow-queue credit events, L1/L0/L0p power-cycle events, M3 bypass and RxQ block reasons, L1 request ACK/NACK counts, request slot 2 classes, and receive-lane flit-type counters through `UNC_UPI_RxL_ANY_FLITS.SLOT2`.

The next family, `UNC_UPI_RxL_BASIC_HDR_MATCH.*`, starts at line 6506 but is not complete within this chunk. Its visible fields show that it matches UPI receive-path headers and begins with `EventCode: "0x05"`; its event name and masks continue after line 6509.

## Dependencies

This chunk depends on external perf infrastructure for meaning and use:

- `tools/perf/pmu-events/jevents.py` parses the JSON, maps `Unit` to PMU names, canonicalizes `EventCode`, and converts masks into perf event configuration terms.
- The generated `pmu-events.c` output and associated perf event tables are build artifacts, not stored in this source chunk.
- Runtime programming depends on the Linux perf uncore PMU drivers for Sapphire Rapids, which interpret `event`, `umask`, `ch_mask`, `fc_mask`, `Counter`, and package scope against hardware registers.
- The top-level Sapphire Rapids map files select this JSON file for the relevant CPU model. That selection logic is outside this chunk.
- Hardware semantics for IRP, M2M, M3UPI, MDF, UPI, virtual networks, message classes, channel masks, and fabric credit behavior are defined by Intel uncore PMU documentation and driver register definitions outside this JSON data.

## Risks And Edge Cases

- The requested range ends mid-object. Lines 6506-6509 alone are not valid JSON and should not be processed independently as a complete event.
- Event-code collisions are intentional but risky for manual edits. Changing a `UMask`, removing it, or moving an event across units can alias a different hardware subevent.
- Counter constraints are significant. In particular, many `M3UPI` events are `Counter: "0"` only; generated metadata may list the event successfully even though runtime grouping can be constrained by limited compatible counters.
- Most complete records are experimental. Tools should expose them consistently, but their names/descriptions may be less stable and their descriptions are often sparse.
- Several descriptions are duplicated or minimal. For example, some `BriefDescription` values are just the event name, which weakens `perf list` usability and makes semantic validation depend on external documentation.
- Optional `FCMask` and `PortMask` appear with zero values. Because `jevents.py` suppresses zero fields, these do not affect generated config strings; a future nonzero edit would affect generated event programming.
- Case varies in hexadecimal strings, such as `0x1c` and `0x1C`. The parser canonicalizes numeric values, but reviews and diffs can be harder to reason about when casing changes without semantic change.
- Derived usage such as average occupancy, queue latency, or bandwidth is not encoded here as metrics. Users must combine raw events correctly, and this file gives no `MetricExpr` guidance.

## Unresolved Cross-Chunk References

- The `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB` object that begins at line 6506 continues into the next chunk and must be merged with subsequent lines to understand its full descriptor.
- Remaining `UNC_UPI_RxL_BASIC_HDR_MATCH.*` variants and later UPI event families are outside this requested range.
- The final closing `]` of the JSON array is outside this chunk, so whole-file validity depends on later chunks.
- The PMU event map that includes this file for Sapphire Rapids is outside this chunk.
- The generated C representation of these events and runtime uncore PMU driver behavior are outside this chunk.
- Intel hardware documentation is needed to validate the precise meanings of message-class abbreviations and fabric-specific terms such as M3UPI, MDF, CRS, VNA, CISGRESS, XPT, TGR, and SBO.


### chunk_950ca266533c_0002 lines 6510-7626

# Chunk Research: chunk_950ca266533c_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-interconnect.json`  
Line range: 6510-7626

## Scope

This chunk is the second and final slice of Sapphire Rapids `uncore-interconnect.json`, a static perf PMU event table consumed by `tools/perf/pmu-events/jevents.py`. It contains JSON object fields for UPI link-layer receive/transmit events, UPI link power and credit events, and the final UBOX message/M2U/RACU events before the file-closing `]`.

The range starts in the middle of the first visible event object, `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB`: its `BriefDescription`, `Counter`, and `EventCode` are at lines 6506-6509 in the previous chunk. From line 6510 onward this slice contains 108 visible `EventName` entries, ending with `UNC_U_RACU_REQUESTS` and the JSON array terminator. The full file parses as 728 event objects.

## APIs And Data Surface

The public surface is data, not executable code. Each object describes a perf event candidate with fields such as:

- `EventName`: the symbolic event name shown to users and embedded into generated PMU event tables.
- `EventCode` and optional `UMask`: the low-level selector values that `jevents.py` converts into perf event encodings such as `event=` and `umask=`.
- `Unit`: maps these entries to uncore PMU families. This chunk uses `UPI` for Ultra Path Interconnect link events and `UBOX` for uncore box events.
- `Counter`: declares allowed counter indexes, mostly `0,1,2,3` for UPI and narrower `0` or `0,1` for UBOX families.
- `BriefDescription` and optional `PublicDescription`: user-facing text surfaced by `perf list` and JSON output modes.
- `Experimental`, `PerPkg`, and occasional `FCMask`/`PortMask`: metadata flags used by perf tooling and generated tables.

Visible UPI families include:

- `UNC_UPI_RxL_BASIC_HDR_MATCH.*` and `UNC_UPI_TxL_BASIC_HDR_MATCH.*` for receive/transmit protocol header matching over non-coherent bypass or standard message classes, with opcode-match variants.
- `UNC_UPI_RxL_FLITS.*`, `UNC_UPI_RxL_ANY_FLITS.*` continuation, `UNC_UPI_TxL_FLITS.*`, and `UNC_UPI_TxL_ANY_FLITS.*` for slot, data, non-data, null, LLCRD, LLCTRL, protocol-header, and aggregate flit counting.
- `UNC_UPI_RxL_BYPASSED.*`, `UNC_UPI_RxL_INSERTS.*`, `UNC_UPI_RxL_OCCUPANCY.*`, `UNC_UPI_RxL_SLOT_BYPASS.*`, `UNC_UPI_TxL_BYPASSED`, `UNC_UPI_TxL_INSERTS`, and `UNC_UPI_TxL_OCCUPANCY` for RxQ/TxQ bypass, allocation, occupancy, and slot-routing behavior.
- `UNC_UPI_RxL_CRC_ERRORS`, `UNC_UPI_RxL_CRC_LLR_REQ_TRANSMIT`, `UNC_UPI_RxL_CREDITS_CONSUMED_*`, and `UNC_UPI_VNA_CREDIT_RETURN_*` for link retry/error and virtual-network credit accounting.
- `UNC_UPI_TxL0P_CLK_ACTIVE.*`, `UNC_UPI_TxL0P_POWER_CYCLES*`, and `UNC_UPI_TxL0_POWER_CYCLES` for transmit-direction L0/L0p clock and power-state residency/transition events.

Visible UBOX families include:

- `UNC_U_EVENT_MSG.*` for received doorbell, interrupt, IPI, MSI, and virtual logical wire messages.
- `UNC_U_M2U_MISC1.*`, `UNC_U_M2U_MISC2.*`, and `UNC_U_M2U_MISC3.*` for M2U receive/transmit channel occupancy or credit-overflow cycle events across CBO/UPI, NCB/NCS, VN0, BL, AK, and AKC categories.
- `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK` for PHOLD assert-to-ack timing.
- `UNC_U_RACU_DRNG.*` and `UNC_U_RACU_REQUESTS` for random-number unit activity and outstanding RACU register requests.

## Control Flow

There is no runtime control flow in this JSON chunk. The effective build-time and runtime flow is:

1. The perf build reads architecture PMU JSON files under `tools/perf/pmu-events/arch/x86/sapphirerapids/`.
2. `jevents.py` parses each object, normalizes fields such as `Unit`, `EventCode`, `UMask`, descriptions, and metadata, then emits generated C event tables.
3. Perf runtime lookup uses those generated tables for `perf list`, event aliases, and event encoding when a user requests Sapphire Rapids uncore UPI or UBOX events.

The order in the chunk is catalogue order by hardware block and family: Rx UPI link-layer events, Tx UPI link-layer and power events, VNA credit return events, then UBOX message/M2U/PHOLD/RACU tail events.

## State And Invariants

- The chunk defines static PMU metadata only; it has no mutable variables, functions, branches, or direct hardware accesses.
- Every event object is part of one top-level JSON array. The final `]` at line 7626 closes the whole file, so trailing-comma and bracket correctness matters for every earlier chunk too.
- `EventName` values are stable API strings for perf users and tests. Renaming or removing them changes user-visible event aliases.
- `EventCode`, `UMask`, and `Counter` encode hardware ABI details. The many related events are not duplicates: suffixes such as `SLOT0`, `SLOT1`, `SLOT2`, `DATA`, `NULL`, `PROTHDR`, `NCB`, `NCS`, and `_OPC` select distinct slot masks, protocol classes, or match controls.
- Most visible events are marked `Experimental: "1"` and `PerPkg: "1"`, which means downstream tooling should preserve those flags rather than infer production/stability status from naming alone.
- Some events intentionally omit `UMask` or `PublicDescription`; perf's parser must tolerate optional fields. This is visible for aggregate events such as CRC, Tx buffer, VNA credit, and RACU request counters.
- `FCMask` and `PortMask` appear on `UNC_UPI_RxL_CREDITS_CONSUMED_VNA` with zero values. These keys are part of the perf event schema even though most neighboring entries do not use them.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` is the primary consumer that parses this JSON and turns entries into generated `pmu-events.c` tables.
- `sources/linux/tools/perf/pmu-events/Build` wires the JSON generation/parsing path into the perf build and includes generated Intel metric/event files.
- `sources/linux/tools/perf/builtin-list.c`, `tools/perf/util/pmu.c`, and related PMU event-table code consume generated descriptions, units, and encodings for `perf list` and event selection.
- Other JSON files in the same Sapphire Rapids directory provide separate PMU event categories and metrics. This chunk only covers the tail of uncore interconnect events and does not define derived metrics.
- Correct interpretation depends on Sapphire Rapids uncore UPI and UBOX hardware documentation for counter semantics, allowed counter indexes, slot encodings, opcode/message-class match bits, and link power-state behavior.

## Risks

- Manual edits can silently generate wrong perf aliases or hardware encodings. JSON validation may pass even if an `EventCode`, `UMask`, `Counter`, or `Unit` is semantically wrong.
- The chunk begins mid-object, so validating `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB` requires the previous chunk for its `BriefDescription`, `Counter`, and `EventCode`.
- Description text contains hardware-specific caveats such as opcode matching requiring message-class enablement, slot masks determining how many flit slots count, LLCRD only applying to slot 2, L0p/L0 latency/bandwidth tradeoffs, and link power states being per link and direction. Shortening these strings can remove important measurement constraints.
- Similar Rx and Tx families use different event codes and sometimes different aggregate names. Copy/paste changes across `RxL` and `TxL` can be hard to catch by schema tests alone.
- Several visible descriptions appear terse or vendor-generated, and a few contain spelling or wording issues such as `waitng` and `ProtDDR`. Treat these as source metadata unless there is an upstream correction, because downstream tests may compare generated strings.
- Optional-field sparsity is intentional. Tools that assume every event has `UMask`, `PublicDescription`, `FCMask`, or `PortMask` would mishandle valid entries in this range.
- UBOX events use fewer counters than UPI events; broad transformations that normalize all `Counter` values to `0,1,2,3` would over-advertise unsupported counters.

## Unresolved Cross-Chunk References

- Lines 1-6509 contain the array start, all earlier IRP/M2M/M3UPI/MDF/UPI events, and the first visible event object's opening fields. The final per-file report must merge those families with this tail chunk.
- The previous chunk is needed to complete the `UNC_UPI_RxL_ANY_FLITS.*` family immediately preceding line 6510 and to provide context for the transition into `UNC_UPI_RxL_BASIC_HDR_MATCH.*`.
- Runtime support for generated tables, PMU unit naming, event lookup, and optional-field handling lives outside this JSON file in perf's `jevents.py`, generated C output, PMU lookup code, and tests.
- Hardware-level meaning for opcode/message-class bits, slot masks, virtual-network credits, L0/L0p transitions, PHOLD, M2U channels, RACU, and DRNG activity is not fully specified by this chunk.

