# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-interconnect.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cf86625eb90f_0001: lines 1-3889
- chunk_80f6dddbf852_0002: lines 3890-4452

## Synthesized Findings

### chunk_cf86625eb90f_0001 lines 1-3889

# Chunk Research: chunk_cf86625eb90f_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-interconnect.json`
Line range: 1-3889

## Scope

This chunk is the opening and majority slice of the Broadwell X uncore interconnect PMU event table used by `tools/perf`. It starts the top-level JSON array and defines hardware event metadata for uncore interconnect monitoring on Intel family/model `GenuineIntel-6-4F`, as selected by `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv`.

The content is declarative JSON data, not executable code. The visible complete event objects cover 395 events across four unit families: 55 `IRP` events, 149 `QPI` events, 150 `R3QPI` events, and 41 `SBOX` events. The range also includes the first field of the next SBOX event at line 3889, but not that event's remaining fields, so this chunk is not standalone valid JSON even though the full source file validates.

The visible event families describe IRP cache/coherency/inbound/outbound request behavior, QPI link-layer and credit behavior, R3QPI ring/QPI routing and credit behavior, and the beginning of SBOX ring-stop and ingress/egress behavior. The chunk ends immediately after the complete `UNC_S_RxR_BYPASS.AK` object and then starts a partial `"Bypass; BL - Bounces"` object whose `EventName`, event code, unit, and mask are outside this requested range.

## APIs And Data

- The public data API is a JSON array of PMU event objects. Each complete object is keyed primarily by `EventName`, `Unit`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `PerPkg`.
- All 395 complete visible events have `EventName`, `Unit`, `Counter`, and `PerPkg`. Most have `EventCode`; clock events such as `UNC_I_CLOCKTICKS` and `UNC_S_CLOCKTICKS` omit it. Many but not all have `UMask` and `PublicDescription`.
- Event names are hierarchical strings such as `UNC_I_TRANSACTIONS.READS`, `UNC_Q_RxL_FLITS_G1.DRS_DATA`, `UNC_R3_VNA_CREDITS_REJECT.SNP`, and `UNC_S_RING_AD_USED.DOWN_EVEN`. The prefix identifies the uncore block, while the suffix names the subevent mask or filter.
- `Unit` maps each event to a Linux perf PMU name through `jevents.py`: `IRP` becomes `uncore_irp`, `QPI` becomes `uncore_qpi`, `R3QPI` becomes `uncore_r3qpi`, and `SBOX` becomes `uncore_sbox`.
- `EventCode` supplies the base `event=...` selector. `UMask` supplies `umask=...` when nonzero. Together these define the encoded event config string generated for perf.
- `PerPkg: "1"` marks the visible events as package-scoped uncore events rather than per-core events.
- `Counter` values are hardware counter-placement metadata such as `"0,1"` for IRP/R3QPI subsets, `"0,1,2,3"` for most QPI/SBOX events, and `"0"` for selected occupancy events. In the currently visible `jevents.py` parser, `Counter` is not converted into a perf event field; it is still important source metadata for compatibility and humans comparing against vendor tables.
- There are no visible metric definitions in this chunk: no `MetricName`, `MetricExpr`, `ScaleUnit`, `MetricGroup`, `Filter`, `PEBS`, `MSRIndex`, or `Errata` keys appear in the requested range.

## Event Coverage

- `UNC_I_*` / `IRP` covers IRP clocks, total cache occupancy, coherent operations, miscellaneous fast path and timeout indicators, RxR ingress insert/full/occupancy events, snoop responses, inbound transactions, TxR stalls, data inserts, and outbound request occupancy.
- `UNC_Q_*` / `QPI` covers QPI clocks, CTO count, direct-to-core spawn success/failure reasons, link power states, Rx/Tx link bypassing, CRC errors, VN0/VN1/VNA credit consumption, cycles-not-empty, flit counts, inserts, occupancy, stall reasons, and TxR credit acquisition/occupancy.
- `UNC_R3_*` / `R3QPI` covers the QPI uclk domain, CBox/home-agent/R2/QPI credit-empty conditions, IOT backpressure/CTS events, R3 ring use by direction and polarity, SBOX credit acquisition/occupancy, egress NACKs, VN0/VN1/VNA credit reject/use/acquisition behavior, and message-class filtering for DRS/HOM/NCB/NCS/NDR/SNP traffic.
- `UNC_S_*` / `SBOX` begins the SBOX section with bounce control, SBOX clocks, fast signal assertion, AD/AK/BL/IV ring-used events, ring bounce and sink-starved counters, RxR busy-starved counters, and the first RxR bypass counters.

## Control Flow

There is no runtime control flow in this source chunk. The control flow is data ingestion by the perf PMU event build tooling:

1. The perf build includes PMU event generation through `sources/linux/tools/perf/Makefile.perf` and the `pmu-events` build directory.
2. `sources/linux/tools/perf/pmu-events/jevents.py` reads architecture JSON files and constructs `JsonEvent` objects.
3. `JsonEvent` lowercases `EventName`, normalizes `BriefDescription` and `PublicDescription`, maps `Unit` to a PMU name, stores `PerPkg`, and builds a config string from `EventCode`, `UMask`, and other recognized event fields.
4. Generated event tables are compiled into perf, where commands such as `perf list` and event resolution can expose or use these Broadwell X uncore events.

The chunk affects runtime behavior indirectly: a user-selected event name resolves to the generated PMU/config metadata, and perf then programs the matching uncore PMU if the kernel exposes the corresponding PMU instance.

## State And Data Effects

- This JSON file has no mutable state and performs no reads or writes by itself.
- Build-time state affected by the file is the generated perf PMU event catalog, including event names, descriptions, PMU names, package-scoped marker, and encoded event/umask values.
- Runtime hardware state is affected only when a user or tool selects one of these generated events. At that point perf programs uncore PMU counters for IRP, QPI, R3QPI, or SBOX devices using the generated event config.
- The data describes counters for occupancy, inserts, credit use/rejects, stalls, bounces, ring use, link states, CRC errors, snoop responses, request classes, and message classes. These are observation points, not software-owned state transitions.
- Some descriptions imply derived usage patterns, such as pairing occupancy and insertion events to calculate average latency or using edge detect to count link power-state entries. The chunk does not itself define those derived metrics.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` is the immediate parser/generator dependency. Its `JsonEvent` class consumes `EventName`, `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Unit`, and `PerPkg` from this chunk.
- `sources/linux/tools/perf/Makefile.perf` drives generation of `pmu-events/pmu-events.c` and `libpmu-events.a`, so invalid JSON or unsupported fields can break the perf build or event catalog generation.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps `GenuineIntel-6-4F` to the `broadwellx` directory containing this file.
- The Linux kernel's Intel uncore PMU drivers must expose matching PMU names such as `uncore_irp`, `uncore_qpi`, `uncore_r3qpi`, and `uncore_sbox`; otherwise generated events may be listed but not usable on a running system.
- Adjacent Broadwell X PMU JSON files, especially other uncore tables in `sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/`, provide complementary cache, memory, and core events. This file covers only the interconnect-related event families.

## Risks And Invariants

- The full file must remain valid JSON. This chunk alone is intentionally incomplete because the requested range ends inside an event object; tooling must validate the full file, not the chunk.
- `EventName` spelling is an ABI-like user-facing contract. Renaming `UNC_Q_RxL_FLITS_G1.DRS_DATA` or changing case/punctuation changes the perf event name exposed to users after `jevents.py` lowercases it.
- `Unit` spelling is significant because it controls PMU mapping. A typo such as changing `R3QPI` would generate a different PMU name and likely make events unusable.
- `EventCode` and `UMask` are hardware selector values. A single wrong bit can cause perf to count a different uncore condition while still producing a syntactically valid event.
- Descriptions contain several apparent vendor-data quirks, including typos such as `PCIDCAHin5t`, `waitng`, and repeated or Haswell-era wording in some ring descriptions. These should not be casually "fixed" unless checked against the authoritative vendor table, because text updates can hide source provenance differences.
- `Counter` is present throughout the visible chunk but is not evidently consumed by `jevents.py`; relying on perf to enforce those counter lists from generated data would be unsafe without checking downstream support.
- Some event groups use mutually exclusive masks and repeated base event codes. Combining masks manually may not preserve the intended semantics when the descriptions say filters are mutually exclusive or tied to hardware queues.
- Several R3QPI descriptions mention message classes and credit pools. Misinterpreting occupancy-style events as simple counts can lead to incorrect derived analysis.

## Unresolved Cross-Chunk References

- The partial event beginning at line 3888 is unresolved in this chunk. Its remaining fields, including `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`, are after line 3889.
- Later lines continue the SBOX section with additional RxR bypass, credit-starved, inserts, occupancy, TxR, and likely remaining unit-family events. Whole-file conclusions about SBOX and UBOX coverage require later chunks.
- The closing bracket of the JSON array is outside this chunk, so this range cannot be parsed independently by JSON tooling.
- Kernel-side PMU driver support and exact PMU instance naming are outside this JSON chunk; this report infers the generated PMU names from `jevents.py` but does not verify runtime kernel registration paths.
- Hardware legality rules beyond `EventCode`, `UMask`, `Counter`, and descriptions are not present here. Constraints such as counter exclusivity, package/socket topology, and whether masks can be combined must be checked against the kernel uncore driver or Intel documentation.


### chunk_80f6dddbf852_0002 lines 3890-4452

# Chunk Research: chunk_80f6dddbf852_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-interconnect.json`
Line range: 3890-4452

## Scope

This chunk is the tail of the Broadwell X uncore interconnect PMU event JSON array used by Linux perf. It covers SBOX ring ingress and egress events from the middle of the `UNC_S_RxR_BYPASS` family through the end of the file, then switches to UBOX fixed-counter, message, filter, PHOLD, RACU, and U2C monitor events.

The requested range starts inside an event object: line 3889 contains the missing opening `BriefDescription` for `UNC_S_RxR_BYPASS.BL_BNC`, while lines 3890-3896 contain the rest of that object. The range ends at the file-level closing `]`, so this chunk contains the final JSON objects for the file but is not a standalone valid JSON document by itself.

## APIs And Data Defined

The data API is the perf PMU event table schema consumed by `tools/perf/pmu-events/jevents.py` and compiled into generated `pmu-events.c` tables. Each visible event object uses string-valued fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `PerPkg`, `Unit`, `BriefDescription`, and sometimes `PublicDescription`.

Visible SBOX event families:

- `UNC_S_RxR_BYPASS.*` on `EventCode` `0x12`, continuing the ingress bypass family with `BL_BNC`, `BL_CRD`, and `IV`. These use counters `0,1,2,3`, `PerPkg` `1`, unit `SBOX`, and masks `0x8`, `0x4`, and `0x20`.
- `UNC_S_RxR_CRD_STARVED.*` on `EventCode` `0x14`, covering ingress credit starvation for `AD_BNC`, `AD_CRD`, `AK`, `BL_BNC`, `BL_CRD`, `IFV`, and `IV`. The mask set is `0x2`, `0x1`, `0x10`, `0x8`, `0x4`, `0x40`, and `0x20`.
- `UNC_S_RxR_INSERTS.*` on `EventCode` `0x13`, covering ingress allocations for `AD_BNC`, `AD_CRD`, `AK`, `BL_BNC`, `BL_CRD`, and `IV`.
- `UNC_S_RxR_OCCUPANCY.*` on `EventCode` `0x11`, covering ingress buffer occupancy for the same `AD_BNC`, `AD_CRD`, `AK`, `BL_BNC`, `BL_CRD`, and `IV` channels.
- `UNC_S_TxR_ADS_USED.*` on `EventCode` `0x4`, covering `AD`, `AK`, and `BL`; these objects do not include `PublicDescription`.
- `UNC_S_TxR_INSERTS.*` on `EventCode` `0x2`, covering egress allocations for `AD_BNC`, `AD_CRD`, `AK`, `BL_BNC`, `BL_CRD`, and `IV`.
- `UNC_S_TxR_OCCUPANCY.*` on `EventCode` `0x1`, covering egress buffer occupancy for `AD_BNC`, `AD_CRD`, `AK`, `BL_BNC`, `BL_CRD`, and `IV`.
- `UNC_S_TxR_STARVED.*` on `EventCode` `0x3`, covering egress injection starvation onto the `AD`, `AK`, `BL`, and `IV` rings.

Visible UBOX event families:

- `UNC_U_CLOCKTICKS`, a fixed counter event using `Counter` `FIXED`, `EventCode` `0xff`, `PerPkg` `1`, and unit `UBOX`.
- `UNC_U_EVENT_MSG.DOORBELL_RCVD` on `EventCode` `0x42`, counter set `0,1`, mask `0x8`, and a description that references filtering by `NCUPMONCTRLGLCTR.ThreadID`.
- `UNC_U_FILTER_MATCH.*` on `EventCode` `0x41`, with variants `DISABLE`, `ENABLE`, `U2C_DISABLE`, and `U2C_ENABLE` using masks `0x2`, `0x1`, `0x8`, and `0x4`.
- `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK` on `EventCode` `0x45`, mask `0x1`, with source `CoreID` filtering semantics in the description.
- `UNC_U_RACU_REQUESTS` on `EventCode` `0x46`; this object has no `UMask`.
- `UNC_U_U2C_EVENTS.*` on `EventCode` `0x43`, with variants `CMC`, `LIVELOCK`, `LTERROR`, `MONITOR_T0`, `MONITOR_T1`, `OTHER`, `TRAP`, and `UMC` using masks `0x10`, `0x4`, `0x8`, `0x1`, `0x2`, `0x80`, `0x40`, and `0x20`.

## Control Flow

There is no executable control flow in this JSON chunk. Its control effect is build-time and runtime data flow through perf's PMU event pipeline:

1. The perf build includes JSON files under `tools/perf/pmu-events/arch`.
2. `jevents.py` parses event objects, normalizes fields such as `EventName`, `EventCode`, `UMask`, `BriefDescription`, and `PublicDescription`, and emits generated C event tables.
3. Perf commands such as `perf list` and event lookup paths use the generated table to expose symbolic events for the Broadwell X model.
4. When a user requests one of these symbolic events, perf maps it to the uncore PMU unit, event selector, unit mask, counter constraints, and per-package scope described in this data.

Within the data itself, ordering groups related unit-mask variants together. Consumers should not require the chunk-local order for syntax, but the surrounding file uses ordering to keep event families readable and to align related masks under shared `EventCode` values.

## State And Data Effects

This chunk has no mutable program state. It defines static metadata that later affects perf's generated event tables and user-visible event discovery.

Relevant state encoded by the chunk includes:

- PMU unit selection via `Unit`: SBOX entries target Broadwell X S-box uncore PMUs; UBOX entries target the U-box uncore PMU.
- Counter availability via `Counter`: SBOX entries use general counters `0,1,2,3`, most UBOX entries use counters `0,1`, and `UNC_U_CLOCKTICKS` uses the dedicated fixed counter.
- Package aggregation via `PerPkg`: all visible events are per-package events.
- Hardware select values via `EventCode` and optional `UMask`.
- User-facing descriptions via `BriefDescription` and `PublicDescription`. Missing `PublicDescription` is allowed and leaves perf with the short description only.

The file validates as full JSON when parsed from line 1 through line 4452. The requested slice alone does not validate because the first visible object is missing its opening key and the enclosing array start is in an earlier chunk.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` is the direct generator that reads this JSON schema and emits C tables for perf.
- `sources/linux/tools/perf/pmu-events/Build` wires the PMU event generation into the perf build, including model-specific arch data under `pmu-events/arch`.
- `sources/linux/tools/perf/pmu-events/pmu-events.h` defines generated table structures consumed by perf utility code.
- `sources/linux/tools/perf/util/pmu.c`, `sources/linux/tools/perf/builtin-list.c`, and test code under `sources/linux/tools/perf/tests/pmu-events.c` consume or verify generated PMU event data.
- The model binding for this file is outside the chunk, normally through the x86 PMU event mapfile and Broadwell X directory layout under `sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/`.
- Hardware semantics depend on Intel Broadwell X uncore PMU documentation for SBOX and UBOX event codes, unit masks, counter constraints, and filter-register meanings.

## Risks And Invariants

- JSON syntax is a whole-file invariant. Because this chunk starts mid-object, chunk-local syntax checks are misleading; full-file validation is required.
- `EventName` strings are part of perf's user-facing API. Renaming any visible event can break scripts, documentation, or saved perf command lines that rely on symbolic event names.
- `EventCode` and `UMask` values must match the hardware PMU encodings. A wrong mask can silently count a different ring channel or UBOX condition while still building successfully.
- `Unit` must remain aligned with the event family. Accidentally moving SBOX events to `UBOX`, or vice versa, would route the event to the wrong uncore PMU.
- `Counter` constraints encode hardware availability. Treating `FIXED` as a programmable counter, or expanding UBOX `0,1` events to SBOX-style `0,1,2,3`, would produce invalid scheduling behavior.
- `PerPkg` is consistently `1` in this chunk; changing it would alter aggregation and display semantics for multi-socket systems.
- Some descriptions contain wording issues from the source data, for example the ingress starvation text says "the Ingress but unable to forward"; tooling should preserve these strings unless there is an intentional upstream data correction.
- Several event objects omit `PublicDescription`, notably `UNC_S_TxR_ADS_USED.*`, `UNC_U_CLOCKTICKS`, and possibly maskless `UNC_U_RACU_REQUESTS` has no `UMask`. These omissions appear schema-supported and should not be treated as local corruption without cross-file schema review.

## Unresolved Cross-Chunk References

- Lines before 3890 contain the beginning of the file, the opening array, earlier IRP/QPI/R2PCIe/R3QPI/SBOX families, and the start of the `UNC_S_RxR_BYPASS.BL_BNC` object. A merged report should include those earlier families and restore the complete object boundary.
- The immediately preceding SBOX chunk contains `UNC_S_RxR_BUSY_STARVED.*` and the `AD_BNC`, `AD_CRD`, and `AK` variants of `UNC_S_RxR_BYPASS`; this chunk only sees the tail of the bypass family.
- The x86 model map that associates Broadwell X CPU identifiers with this directory is outside this chunk.
- Generated `pmu-events.c` output is outside this source file, so exact transformed field names, lowercasing behavior, and final C table placement must be verified from `jevents.py` or generated build artifacts.
- Hardware documentation is outside the repository chunk. Correctness of Broadwell X SBOX/UBOX event encodings cannot be proven from this JSON alone.

