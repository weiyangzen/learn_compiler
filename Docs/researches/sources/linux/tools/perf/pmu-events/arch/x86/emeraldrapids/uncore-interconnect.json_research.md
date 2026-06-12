# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0b7c1e9d77b5_0001: lines 1-6509
- chunk_36d3a24fb629_0002: lines 6510-7626

## Synthesized Findings

### chunk_0b7c1e9d77b5_0001 lines 1-6509

# Chunk Research: chunk_0b7c1e9d77b5_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json`

Line range: 1-6509

## Scope

This chunk is the opening portion of a Linux perf PMU events JSON file for Intel Emerald Rapids uncore interconnect events. It starts the top-level JSON array and contains 621 complete event objects plus the first three fields of the next event object. The chunk covers event definitions for `IRP`, `M2M`, `M3UPI`, `MDF`, and the beginning of `UPI`.

No `MetricName`, `MetricExpr`, `MetricGroup`, or `ScaleUnit` entries are visible in this range. The exposed API surface is therefore the static perf PMU event table schema consumed by the perf pmu-events generator, not callable code.

## API Surface

Each complete record is a JSON object describing one perf event. The visible schema fields are:

- `EventName`: public symbolic event selector used by perf users and generated PMU tables.
- `EventCode`: hexadecimal hardware event select value.
- `UMask`: hexadecimal unit-mask/filter value for most subevents.
- `Counter`: allowed uncore counter indexes, commonly `0,1`, `0,1,2,3`, or only `0` for many `M3UPI` pipeline events.
- `Unit`: uncore PMU block name. Visible values are `IRP`, `M2M`, `M3UPI`, `MDF`, and `UPI`.
- `PerPkg`: set to `"1"` on nearly all complete records, indicating package-scoped uncore accounting.
- `Experimental`: present on most records in this chunk, marking event descriptions as experimental in the generated perf metadata.
- `BriefDescription` and sometimes `PublicDescription`: human-facing descriptions used by `perf list` and related tooling.

Visible complete event counts by `Unit`:

- `IRP`: 54 complete events, lines 1-531.
- `M2M`: 186 complete events, lines 534-2423.
- `M3UPI`: 324 complete events, lines 2426-5932.
- `MDF`: 14 complete events, lines 5935-6086.
- `UPI`: 42 complete events completed by line 6505.

The chunk ends after `EventCode` for the next `UPI` object, so that trailing record is incomplete here and must not be counted as complete in isolation.

## Event Families

`IRP` lines 1-531 define inbound request path and IIO-related counters:

- Cache and queue occupancy/cycle events such as `UNC_I_CACHE_TOTAL_OCCUPANCY.MEM`, `UNC_I_CLOCKTICKS`, FAF full/insert/occupancy/transaction events, and IRP inbound/outbound insert masks.
- Miscellaneous fast/slow path, secondary insert, lost-forward, and received-valid/invalid events.
- Snoop response events grouped by hit/miss, MESI state, and snoop operation classes.
- Egress queue and credit stall events for `TxC`, `TxR2`, and `TxS` paths.

`M2M` lines 534-2423 define memory-to-memory and memory controller interconnect events:

- Clockticks and CMS clockticks.
- Direct-to-core and direct-to-UPI taken/not-taken/override events, including directory-state, credit, CISGRESS, egress, non-CISGRESS, and PMM-hit filters.
- Directory hit, lookup, miss, and update families. These include clean/dirty state filters and state-transition filters such as `A2I`, `A2S`, `I2A`, `I2S`, `S2A`, and `S2I`.
- IMC read/write families covering channel 0, channel 1, all channels, normal/isochronous traffic, TGR-origin traffic, NMCache/NM1LM, PMM, and DDR-as-cache/memory modes.
- Prefetch CAM insert/drop/merge/no-merge/occupancy/response-miss/dealloc events.
- Tracker, write tracker, WPQ, TGR credit, tag hit/miss, and RxC AD insert/occupancy events.

`M3UPI` lines 2426-5932 is the largest visible section and describes bridge traffic between M3 and UPI:

- Credit-empty events for CHA AD and M2 BL destinations.
- Direct send and egress ordering events.
- Multi-slot flit receive events over AD, AK, and BL slots.
- Receive pipeline arbitration families for lost arbitration, no remote credits, unable-to-request, bypass, credit occupancy, cycles not empty, data/header flit generation, flits sent/not sent, held states, packing misses, VNA credit usage, and prefetch flow.
- Transmit pipeline queue families for AD/AK/BL arbitration failures, flow queue bypass, queue-not-empty cycles, inserts, occupancy, and writeback occupancy.
- Peer credit events, virtual network credit used/no-credit families for VN0 and VN1, writeback pending/occupancy comparison events, and XPT prefetch lifecycle events.

`MDF` lines 5935-6086 define mesh/data fabric CRS transmit-ring and distress counters:

- `UNC_MDF_CRS_TxR_INSERTS.*` for AD/AK/AKC/BL/IV credited or bounceable insert classes.
- `UNC_MDF_CRS_TxR_V_BOUNCES.*` for cycles where vertical-ring messages bounce at SBO ingress by traffic class.
- `UNC_MDF_FAST_ASSERTED.*` for distress-signal assertion cycles on AD bounceable and BL credited paths.

`UPI` starts at line 6089 and continues through the chunk boundary:

- `UNC_UPI_CLOCKTICKS`, direct packet attempt filters, VNA credit shortage filters, L1/L0/L0p/link-init power-state cycles, L1 request/NAck events, M3 bypass/RXQ/credit-return blocked events, request-slot2 filters, and receive-link flit-class counters.
- The complete receive-link any-flits family in this chunk includes data, link-layer credit/control/null, protocol header, and slot0/slot1/slot2 masks.

## Control Flow

There is no executable control flow in this JSON file. Build-time control flow is data-driven:

1. The perf PMU-events tooling reads the JSON array for the Emerald Rapids model directory.
2. Each object is parsed as an event definition.
3. `Unit`, `EventCode`, `UMask`, `Counter`, and package flags become generated event metadata.
4. Description fields become user-visible documentation in perf event listings.
5. At runtime, perf resolves an event name to its generated encoding and programs the corresponding uncore PMU counter subject to `Counter` and `Unit`.

The ordering inside the chunk is grouped by uncore block and event family. Families often share a single `EventCode` while varying `UMask`, which is important for generated table compactness and for reviewers checking mutually exclusive or aggregating masks.

## State And Data Semantics

All state represented here is declarative hardware counter metadata. Important state dimensions visible in the chunk include:

- Package scope via `PerPkg: "1"`.
- Counter constraints via `Counter`. Some `M3UPI_RxC*`, credit, VN, writeback, and XPT prefetch events are constrained to counter `0`, while most `M2M`, `MDF`, and `UPI` events use counters `0,1,2,3`; `IRP` uses `0,1`.
- Experimental status via `Experimental: "1"`, which is frequent and signals that descriptions/availability may be less stable.
- Traffic classes and virtual networks encoded in event suffixes and masks: AD, AK, AKC, BL, IV, REQ, SNP, RSP, WB, NCB, NCS, VNA, VN0, and VN1.
- Memory-mode and target state encoded in M2M suffixes: PMM, NMCache, NM1LM, DDR-as-cache, DDR-as-memory, clean/dirty directory states, and A/I/S/P directory states.
- Link power state semantics in UPI power events: L0, L0p, L1, PHY initialization, L1 request, and L1 NAck.

Because no metrics are visible, this chunk does not define derived formulas or dependencies between event values. Any ratios or higher-level metrics must come from another file or chunk.

## Dependencies

Primary dependencies are repository-local perf PMU-events infrastructure:

- `sources/linux/tools/perf/pmu-events/jevents.py` parses JSON event files and emits generated event tables.
- `sources/linux/tools/perf/pmu-events/models.py`, `metric.py`, and related pmu-events helpers define the accepted data model for fields such as `EventName`, `EventCode`, `UMask`, descriptions, and metrics.
- `sources/linux/tools/perf/pmu-events/Build` and architecture map files decide which model directories are included in a perf build.
- Runtime consumers are perf commands that list and resolve generated PMU events for the target CPU model and uncore PMU units.

This file also depends on the surrounding JSON array remaining syntactically valid across chunk boundaries. The chunk by itself is not a standalone JSON document because it ends in the middle of an object.

## Risks

- The chunk boundary cuts through the event beginning at lines 6506-6509. Any chunk-local parser will fail unless it is aware that this is a partial slice.
- Event descriptions are inconsistent in quality. Some `BriefDescription` fields are just the event name, while others have richer `PublicDescription` text. Generated user docs will inherit that inconsistency.
- Most visible records are marked `Experimental`, so downstream users should not assume long-term naming or semantic stability.
- Several families use dense bitmask variants under the same `EventCode`; a wrong `UMask` changes the measured traffic class while leaving the name superficially similar.
- Counter constraints are easy to lose during transformations. In particular, many `M3UPI` events specify only counter `0`, unlike broader `0,1,2,3` blocks.
- The file contains package-level uncore events. Tools or documentation that present them like per-core events would mislead users about aggregation scope.
- Public descriptions reference hardware terminology such as CBox, SMI3, BGF, TGR, PMM, VNA, VN0/VN1, NCB/NCS, and UPI link power states; these are not defined locally in the chunk.

## Unresolved Cross-Chunk References

- The incomplete object starting at line 6506 is `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB` based on the following line after this chunk, but within the requested range only `BriefDescription`, `Counter`, and `EventCode` are visible. Its `EventName`, `PublicDescription`, `UMask`, `Unit`, `PerPkg`, and `Experimental` fields must be read from the next chunk.
- The `UPI` section clearly continues after this chunk with more receive-link header-match events. Whole-file research should merge those with the complete `UPI` families started here.
- The top-level JSON array closing bracket is outside this chunk.
- Any model mapping that associates the `emeraldrapids` directory with CPU identifiers is outside this file and likely in a map file elsewhere under `pmu-events/arch/x86`.
- Hardware glossary definitions for abbreviations used in event names and descriptions are not present in this chunk.



### chunk_36d3a24fb629_0002 lines 6510-7626

# Chunk Research: chunk_36d3a24fb629_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-interconnect.json`
Line range: 6510-7626

## Scope

This chunk is the final slice of the Emerald Rapids uncore interconnect PMU event JSON file. It starts inside the already-open `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB` object and ends with the file's closing `]` array terminator at line 7626.

The content is data-only JSON. It defines the tail of one partial event object plus 107 complete event objects visible in this range, for 108 visible `EventName` entries. The visible unit split is 80 `UPI` events and 28 `UBOX` events. There are no functions, classes, local variables, loops, or executable branches in the file itself.

## APIs And Data Defined

The API surface is the set of perf PMU event records consumed by the `tools/perf/pmu-events` generator. Each event object uses the standard perf JSON keys visible in this chunk:

- `EventName`: exported event identifier, later lowercased by `jevents.py` for generated C tables.
- `BriefDescription` and sometimes `PublicDescription`: short and long help text exposed through perf event listings.
- `EventCode`: hardware event selector.
- `UMask`, `FCMask`, and `PortMask`: event qualifier fields when nonzero.
- `Counter`: legal programmable counter indexes.
- `Unit`: PMU unit name, here `UPI` or `UBOX`.
- `PerPkg`: package aggregation flag.
- `Experimental`: marks many events as experimental metadata.

Visible `UPI` event families:

- Receive path basic header match events for non-coherent bypass/standard traffic: `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB`, `.NCB_OPC`, `.NCS`, and `.NCS_OPC` at event code `0x05`.
- Receive queue latency and health events: `UNC_UPI_RxL_BYPASSED.SLOT0-2`, `UNC_UPI_RxL_INSERTS.SLOT0-2`, and `UNC_UPI_RxL_OCCUPANCY.SLOT0-2`.
- Receive CRC and retry/link-layer recovery events: `UNC_UPI_RxL_CRC_ERRORS` and `UNC_UPI_RxL_CRC_LLR_REQ_TRANSMIT`.
- Receive credit consumption events for `VN0`, `VN1`, and `VNA`, with `UNC_UPI_RxL_CREDITS_CONSUMED_VNA` carrying explicit zero `FCMask` and `PortMask`.
- Receive flit classifications under `UNC_UPI_RxL_FLITS.*`, covering all data, all null, data, idle, LLCRD, LLCTRL, non-data, null, protocol headers, and slot 0/1/2 masks.
- Receive slot bypass route counters `UNC_UPI_RxL_SLOT_BYPASS.S0_RXQ1`, `.S0_RXQ2`, `.S1_RXQ0`, `.S1_RXQ2`, `.S2_RXQ0`, and `.S2_RXQ1`.
- Transmit L0/L0p power and clock-state events: `UNC_UPI_TxL0P_CLK_ACTIVE.*`, `UNC_UPI_TxL0P_POWER_CYCLES`, `UNC_UPI_TxL0P_POWER_CYCLES_LL_ENTER`, `UNC_UPI_TxL0P_POWER_CYCLES_M3_EXIT`, and `UNC_UPI_TxL0_POWER_CYCLES`.
- Transmit any-flit and valid-flit classification events under `UNC_UPI_TxL_ANY_FLITS.*` and `UNC_UPI_TxL_FLITS.*`.
- Transmit basic header match events under `UNC_UPI_TxL_BASIC_HDR_MATCH.*`.
- Transmit queue and VNA credit return events: `UNC_UPI_TxL_BYPASSED`, `UNC_UPI_TxL_INSERTS`, `UNC_UPI_TxL_OCCUPANCY`, `UNC_UPI_VNA_CREDIT_RETURN_BLOCKED_VN01`, and `UNC_UPI_VNA_CREDIT_RETURN_OCCUPANCY`.

Visible `UBOX` event families:

- Message receive classification: `UNC_U_EVENT_MSG.DOORBELL_RCVD`, `.INT_PRIO`, `.IPI_RCVD`, `.MSI_RCVD`, and `.VLW_RCVD`.
- M2U miscellaneous cycle counters under `UNC_U_M2U_MISC1.*`, `UNC_U_M2U_MISC2.*`, and `UNC_U_M2U_MISC3.*`, mostly single-counter events with bitmask-style `UMask` values.
- PHOLD timing: `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`.
- RACU and DRNG activity: `UNC_U_RACU_DRNG.PFTCH_BUF_EMPTY`, `.RDRAND`, `.RDSEED`, and `UNC_U_RACU_REQUESTS`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is JSON array order, which controls how the generator reads and emits the event table.

The indirect build and runtime flow is:

1. The perf PMU event build tooling reads this JSON file with Python `json.load`.
2. `tools/perf/pmu-events/jevents.py` converts each JSON dictionary to a `JsonEvent`.
3. `JsonEvent` lowercases `EventName`, maps `Unit` to a Linux PMU name, parses `EventCode`, and appends nonzero qualifier fields such as `UMask`, `FCMask`, and `PortMask` to the generated event string.
4. The generated PMU event tables are compiled into perf.
5. On Emerald Rapids systems matched through the x86 PMU map, perf exposes these names and encodings for `perf list`, event aliases, and user-requested measurements.

Within the data, event families use mask-based selection rather than code branching. Examples include slot masks `0x1`, `0x2`, `0x4`; flit class masks such as `0x8`, `0x10`, `0x20`, `0x40`, and `0x80`; combined masks such as `0xf`, `0x27`, `0x47`, `0x87`, and `0x97`; and opcode-match variants adding `0x100` to the non-opcode base masks.

## State And Data Effects

The JSON file itself has no mutable state and performs no I/O. Its state effect occurs when perf's generated event tables include these records.

Observable generated state includes:

- Event names and descriptions available to users through perf.
- Event selectors such as `event=0x05`, `event=0x03`, `event=0x04`, `event=0x02`, `event=0x42`, `event=0x4d`, `event=0x4e`, and `event=0x4f`.
- Qualifier strings such as `umask=0xe`, `umask=0x10e`, `umask=0xf`, `umask=0x97`, or slot-specific `umask=0x1/0x2/0x4`.
- PMU-unit routing derived from `Unit`: `UPI` becomes the generated uncore UPI PMU name, while `UBOX` is handled by the fallback `uncore_ubox` naming path in `jevents.py`.
- Package aggregation metadata from `PerPkg`.
- Counter availability metadata from `Counter`.

The events describe hardware state in UPI receive/transmit links, link power states, flit buffers, CRC/LLR recovery, credit flow, and UBOX message/M2U/RACU channels. They do not program those hardware counters by themselves; perf uses them as aliases and event encodings when a user selects an event.

## Dependencies

- Parsed by `sources/linux/tools/perf/pmu-events/jevents.py`, especially `JsonEvent.__init__`, which consumes `EventName`, `BriefDescription`, `PublicDescription`, `EventCode`, `Unit`, `PerPkg`, `UMask`, `FCMask`, `PortMask`, and related fields.
- Emerald Rapids model selection is declared in `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` with `GenuineIntel-6-CF,v1.21,emeraldrapids,core`.
- Adjacent files in `sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/` provide other PMU event domains and metrics for the same model. This chunk covers only the uncore-interconnect tail.
- The Linux perf uncore PMU drivers must expose PMU names and format fields compatible with generated strings such as `event=`, `umask=`, `ch_mask=`, and `fc_mask=`.
- JSON validity depends on the full file, not this chunk alone. The first visible object starts before line 6510, and the closing array bracket appears at line 7626.

## Risks And Invariants

- The first visible event is partial in this chunk. Its `BriefDescription`, `Counter`, and `EventCode` are above line 6510, so chunk-local parsing from line 6510 alone is not valid JSON.
- Line 7626 closes the entire file array. Any merged per-file report must preserve that this chunk is the terminal chunk for this source file.
- `jevents.py` suppresses zero-valued qualifier fields when building event strings. The explicit zero `FCMask` and `PortMask` on `UNC_UPI_RxL_CREDITS_CONSUMED_VNA` are metadata in source but will not emit `fc_mask=` or `ch_mask=` qualifiers through the normal generator path.
- `EventName` values are lowercased by generation. Name collisions that differ only by case would collapse in generated lookup behavior.
- Many entries are marked `Experimental`; tooling or user documentation may treat these differently from stable events.
- Repeated event-code families depend on distinct masks. A typo in a single `UMask` can silently alias two names to the same hardware encoding or move a name to the wrong slot/flit/message class.
- Several descriptions encode operational guidance, such as using bypass versus flit counts to infer queueing, using occupancy with not-empty/insert events for averages, and using edge detect for L0/L0p transition counts. Losing `PublicDescription` text reduces perf's ability to explain correct interpretation.
- Some descriptions contain source typos or wording issues visible in this chunk, including `bypasssed`, `waitng`, `ProtDDR`, and a double period after `LLR_REQ_NACKs`. These are documentation-quality risks rather than parser errors.
- `Counter` differs by unit family: most `UPI` events allow `0,1,2,3`; message and PHOLD `UBOX` events allow `0,1`; many M2U/RACU DRNG events allow only `0`. Broadening or narrowing these lists changes scheduling constraints for perf.

## Unresolved Cross-Chunk References

- The complete `UNC_UPI_RxL_BASIC_HDR_MATCH.NCB` object begins before line 6510. The missing fields must be recovered from the previous chunk for full-object reporting.
- Earlier receive-path `UNC_UPI_RxL_ANY_FLITS.*` entries are visible immediately before this chunk and likely complete the receive flit taxonomy paired with the transmit `UNC_UPI_TxL_ANY_FLITS.*` events in this chunk.
- Earlier chunks likely contain the beginning and middle of `uncore-interconnect.json`, including other interconnect units and event families needed for whole-file summaries.
- Full generated output cannot be inferred from this chunk alone because event table naming, model grouping, metrics, and emitted C structure placement are controlled by `jevents.py`, mapfile metadata, and neighboring JSON files.

