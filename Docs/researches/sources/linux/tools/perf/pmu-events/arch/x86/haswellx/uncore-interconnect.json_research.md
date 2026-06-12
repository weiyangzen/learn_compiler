# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/uncore-interconnect.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_bddf6335c29f_0001: lines 1-3920
- chunk_6581794e160c_0002: lines 3921-4392

## Synthesized Findings

### chunk_bddf6335c29f_0001 lines 1-3920

# Chunk Research: chunk_bddf6335c29f_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/haswellx/uncore-interconnect.json`
Line range: 1-3920

## Scope

This chunk is the first 3,920 lines of the Haswell-EP/HaswellX perf PMU event table for uncore interconnect units. The full source file is a JSON array consumed by the Linux `perf` PMU event generation path; this chunk contains the opening `[` and 398 complete event objects, then starts one more SBOX event object at lines 3919-3920.

The content is data-only. It defines event metadata for Intel uncore PMUs and contains no functions, classes, executable code, or local algorithms.

## APIs and Event Schema

Each complete object in this chunk exposes one perf event definition using the pmu-events JSON schema:

- `EventName` is the user-visible perf event name, such as `UNC_I_TRANSACTIONS.READS`, `UNC_Q_TxL_FLITS_G1.HOM_REQ`, `UNC_R3_VNA_CREDITS_REJECT.SNP`, or `UNC_S_RxR_CRD_STARVED.IFV`.
- `EventCode` and optional `UMask` encode the hardware event selector and unit mask programmed by perf.
- `Counter` lists the counter indexes that can count the event. IRP and R3QPI entries generally use `0,1`; QPI and SBOX entries generally use `0,1,2,3`, with a few R3QPI occupancy events restricted to counter `0`.
- `Unit` names the uncore PMU block. Complete records in this chunk are split across 55 `IRP`, 149 `QPI`, 147 `R3QPI`, and 47 `SBOX` events.
- `PerPkg` is consistently `1`, indicating package-scoped uncore events.
- `BriefDescription` and `PublicDescription` provide short and detailed descriptions shown through perf tooling.

Visible event families include:

- `UNC_I_*` IRP events for inbound request pipe activity: cache total occupancy, coherent operation types, miscellaneous fast/slow path activity, RxR queue inserts/full/occupancy, snoop responses, inbound transaction type filters, and TxR egress credit stalls.
- `UNC_Q_*` QPI link-layer events: QPI clocks, cluster trigger output counts, Direct2Core success/failure causes, link power-state cycles, Rx/Tx flit buffer bypass/occupancy/inserts, CRC/LLR stalls, flit-class counts, VN0/VN1/VNA credit consumption, Rx stalls, Tx credit acquired/occupancy, and VNA credit returns.
- `UNC_R3_*` R3QPI bridge/ring events: clock ticks, CBo/HA/R2/QPI credit-empty filters, IOT backpressure and CTS status, ring AD/AK/BL/IV usage, sink starvation, RxR cycles-not-empty/inserts/occupancy, SBo credit acquisition/occupancy, no-SBo-credit stalls, TxR NACKs, and VN0/VN1/VNA credit used/reject/acquired events.
- `UNC_S_*` SBOX events at the start of the SBOX section: bounce control, SBOX clock ticks, fast-path asserted cycles, ring AD/AK/BL/IV usage, ring bounce/sink-starved filters, RxR busy-starved filters, bypass filters, and the beginning of RxR credit-starved filters.

## Control Flow

There is no runtime control flow in this chunk. Selection behavior is declarative:

- perf/jevents reads each JSON object and converts fields into generated PMU event tables.
- `EventCode` plus `UMask` select the underlying hardware event and subevent.
- Suffixes on `EventName` model logical filters, for example message classes (`DRS`, `HOM`, `NCB`, `NCS`, `NDR`, `SNP`), virtual networks (`VN0`, `VN1`, `VNA`, `VN_SHR`), ring directions (`CW`, `CCW`, `UP`, `DOWN`), and queue/ring lanes (`AD`, `AK`, `BL`, `IV`).
- Some descriptions explicitly define analytical relationships rather than code flow, such as using occupancy with inserts or cycles-not-empty to calculate average lifetime or average occupancy.

## State and Data Model

The modeled state is HaswellX uncore interconnect hardware state:

- IRP state covers request occupancy, inbound transaction classes, coherency operations, snoop responses, queue allocation/full/occupancy, and egress credit stalls toward R2PCIe/switch paths.
- QPI state covers link power modes, flit transfer classes, link-layer retry/CRC behavior, flit buffer pressure, message-class virtual-network credits, Direct2Core routing, and QPI egress credit availability.
- R3QPI state covers bridge/ring transfer pressure between CBo/HA/R2/QPI/SBo blocks, credit pools, backpressure, NACKs, ring direction usage, and VN credit fallback/rejection.
- SBOX state covers SBo ring usage, bounces, sink starvation, ingress busy/credit starvation, and bypass behavior.

The JSON objects are effectively a hardware ABI for perf event naming and encoding. Numeric encodings and event names must match the processor PMU specification and the kernel perf driver expectations.

## Dependencies

- The file belongs to the Linux perf pmu-events tree for `arch/x86/haswellx`; `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps `GenuineIntel-6-3F` to the `haswellx` model directory.
- `sources/linux/tools/perf/pmu-events/jevents.py` is the generator that consumes these JSON records and emits generated C tables. Its `unit_to_pmu()` mapping falls back from `Unit` strings to PMU names such as `uncore_irp`, `uncore_qpi`, `uncore_r3qpi`, and `uncore_sbox`.
- The hardware semantics depend on HaswellX uncore PMU support in perf and on kernel uncore PMU instances exposing matching counters and format fields.
- The event descriptions reference architectural concepts not defined in this chunk, including IRP, QPI, R3/BGF, SBo, CBo, HA, R2PCIe, VNA/VN0/VN1, DRS/HOM/NCB/NCS/NDR/SNP, AD/AK/BL/IV rings, L0/L0p/L1, LLR, and Direct2Core/RBT.

## Risks

- Lines 1-3920 are not standalone valid JSON: the chunk ends after the opening fields of an `UNC_S_RxR_CRD_STARVED.IV` object, with the remaining fields and closing braces in the next chunk.
- Renaming an `EventName`, changing `EventCode`/`UMask`, changing `Counter`, or changing `Unit` can silently break perf event lookup or program the wrong hardware selector.
- Several events share an `EventCode` and differ only by `UMask`; preserving those masks is essential for correct subevent filtering.
- Some descriptions contain likely source spelling/wording defects, such as `PCIDCAHin5t`, `bypasssed`, `Sbo`, and "Ingress but unable". These are user-visible documentation strings but may be intentionally inherited from vendor material.
- Some brief descriptions appear duplicated or mismatched with event names in the R3QPI NACK area, for example `UNC_R3_TxR_NACK.UP_AD`, `UP_AK`, and `UP_BL` have descriptions that mention different rings/directions. Treat as data quality risk requiring hardware manual or upstream comparison before editing.
- Analytical descriptions are easy to misinterpret: occupancy events accumulate per-cycle occupancy, while insert/acquired/used/reject events count occurrences; derived latency or bandwidth calculations require pairing the correct event families.

## Unresolved Cross-Chunk References

- The file's JSON array continues after this chunk through line 4392. The closing array bracket and final 48 event objects are outside the requested line range.
- The event object that starts at line 3919 with `BriefDescription: "Injection Starvation; IV"` is incomplete in this chunk; its `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `UMask`, `Unit`, and closing delimiters are in the next chunk.
- The rest of the SBOX section is outside this chunk, including remaining `UNC_S_RxR_INSERTS`, `UNC_S_RxR_OCCUPANCY`, SBOX TxR credit/acquired/occupancy, and any later SBOX event families.
- Use sites and generated output are outside this chunk; validating whether these events appear correctly in `perf list` requires running the pmu-events generation path and checking the generated `pmu-events.c` tables.


### chunk_6581794e160c_0002 lines 3921-4392

# Chunk Research: chunk_6581794e160c_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/haswellx/uncore-interconnect.json`
Line range: 3921-4392

## Scope

This chunk is the final slice of the Haswell-EX/Haswell-X uncore interconnect PMU event JSON file. It is declarative event metadata consumed by Linux `perf` tooling, not executable C code. The range starts in the middle of the `UNC_S_RxR_CRD_STARVED.IV` SBOX event object and ends with the closing `]` of the JSON array.

The complete objects visible after the partial opener cover SBOX ring ingress/egress allocation, occupancy, ADS-used, and starvation events, then transition into UBOX clock, event-message, filter-match, PHOLD, RACU, and U2C monitor events. All visible events are package-scoped through `"PerPkg": "1"` and describe uncore counters rather than per-core architectural counters.

## APIs And Event Surface

The public surface is the PMU event table entries exported to the perf event database. Each object defines an event alias with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `BriefDescription`, optional `PublicDescription`, and `PerPkg`.

Visible SBOX event families:

- `UNC_S_RxR_CRD_STARVED.IV`: tail of an ingress credit-starvation event, with event code `0x14`, unit mask `0x20`, counters `0,1,2,3`, and unit `SBOX`.
- `UNC_S_RxR_INSERTS.*`: ingress allocation events for AD bounces, AD credits, AK, BL bounces, BL credits, and IV. These all use event code `0x13`, counters `0,1,2,3`, unit `SBOX`, and per-ring/unit masks `0x2`, `0x1`, `0x10`, `0x8`, `0x4`, and `0x20`.
- `UNC_S_RxR_OCCUPANCY.*`: ingress buffer occupancy events for the same AD/AK/BL/IV categories. These use event code `0x11` and the same masks as `RxR_INSERTS`.
- `UNC_S_TxR_ADS_USED.AD`, `.AK`, and `.BL`: egress ADS-used events using event code `0x4`, unit masks `0x1`, `0x2`, and `0x4`. These have only brief descriptions and no public description text.
- `UNC_S_TxR_INSERTS.*`: egress allocation events for AD bounces, AD credits, AK, BL bounces, BL credits, and IV. These use event code `0x2`.
- `UNC_S_TxR_OCCUPANCY.*`: egress buffer occupancy events for the same AD/AK/BL/IV categories. These use event code `0x1`.
- `UNC_S_TxR_STARVED.AD`, `.AK`, `.BL`, and `.IV`: egress injection-starvation events onto the AD, AK, BL, and IV rings. These use event code `0x3` and unit masks `0x1`, `0x2`, `0x4`, and `0x8`.

Visible UBOX event families:

- `UNC_U_CLOCKTICKS`: UBOX clock ticks on counters `0,1`; this entry has no explicit `EventCode` or `UMask` in the chunk.
- `UNC_U_EVENT_MSG.DOORBELL_RCVD`: virtual logical wire or doorbell message received, using event code `0x42`, unit mask `0x8`, counters `0,1`.
- `UNC_U_FILTER_MATCH.DISABLE`, `.ENABLE`, `.U2C_DISABLE`, and `.U2C_ENABLE`: filter match events, all using event code `0x41` with masks `0x2`, `0x1`, `0x8`, and `0x4`.
- `UNC_U_PHOLD_CYCLES.ASSERT_TO_ACK`: PHOLD assert-to-ack cycles, using event code `0x45`, mask `0x1`.
- `UNC_U_RACU_REQUESTS`: outstanding RACU/register request tracking, using event code `0x46` and no visible `UMask`.
- `UNC_U_U2C_EVENTS.*`: events sent from uncore to core thread 0/1 or all cores, including `CMC`, `LIVELOCK`, `LTERROR`, `MONITOR_T0`, `MONITOR_T1`, `OTHER`, `TRAP`, and `UMC`. These use event code `0x43` with masks `0x10`, `0x4`, `0x8`, `0x1`, `0x2`, `0x80`, `0x40`, and `0x20`.

## Control Flow

There is no runtime control flow in this chunk. The operational flow is data driven:

1. The perf PMU event build tooling reads this JSON array as architecture-specific event metadata.
2. Each event object becomes a named perf event alias for Haswell-X uncore PMUs.
3. At runtime, user-facing event names such as `UNC_S_TxR_OCCUPANCY.AD_CRD` are resolved to unit-specific PMU configuration fields.
4. Perf programs the relevant uncore PMU unit, counter set, event code, and unit mask described by the selected object.

The file order groups related hardware event families. The SBOX section proceeds from ingress credit starvation into ingress allocation/occupancy, egress ADS usage, egress allocation/occupancy, and egress starvation. The chunk then switches to UBOX package-management and uncore-to-core event delivery counters before the JSON array closes.

## State And Data Effects

- This chunk defines no mutable program state; it encodes hardware PMU event metadata.
- `Unit` selects the uncore PMU block. Most of the chunk targets `SBOX`; the final section targets `UBOX`.
- `Counter` constrains which physical counters can count each event. SBOX events in this range use counters `0,1,2,3`, while UBOX events use counters `0,1`.
- `EventCode` and `UMask` are the key hardware programming values. Events in the same family share an event code and differ primarily by unit mask.
- `PerPkg: "1"` marks these events as package-level uncore events rather than per-logical-CPU events.
- `BriefDescription` provides the alias label shown in event listings; `PublicDescription`, where present, provides longer help text for users and documentation generation.
- The repeated AD/AK/BL/IV and bounce/credit naming scheme is semantically meaningful. It distinguishes ring types and traffic classes rather than duplicate data.

## Dependencies

- The chunk depends on the surrounding JSON array syntax from earlier lines. Because line 3921 starts inside an object, the object key order and opening `{` for `UNC_S_RxR_CRD_STARVED.IV` are outside this range.
- Linux perf PMU event tooling expects this schema and string-encoded values for fields such as `EventCode`, `UMask`, `Counter`, `Unit`, and `PerPkg`.
- Runtime interpretation depends on the Haswell-X uncore PMU driver and perf's generated event tables mapping `SBOX` and `UBOX` unit names to discoverable PMUs.
- Hardware semantics come from Intel uncore performance monitoring documentation. The JSON describes names, codes, masks, counters, and prose, but not complete programming rules, counter overflow behavior, privilege constraints, or errata.
- The rest of `uncore-interconnect.json` defines earlier QPI/R2PCI/R3QPI/IIO/SBOX event families and the earlier members of `UNC_S_RxR_CRD_STARVED.*`.

## Risks And Invariants

- Manual edits are risky because event names, event codes, masks, and unit names are a hardware ABI for perf users. A syntactically valid JSON change can silently program the wrong uncore counter.
- The chunk starts mid-object. Any chunk-level validation must include preceding lines to parse the full JSON array.
- Some entries intentionally omit fields that most neighboring entries have. `UNC_U_CLOCKTICKS` has no visible `EventCode` or `UMask`, `UNC_U_RACU_REQUESTS` has no `UMask`, and `UNC_S_TxR_ADS_USED.*` lacks `PublicDescription`; consumers must tolerate schema variability already present in perf event files.
- `PublicDescription` text contains visible wording issues, such as "the Ingress but unable to forward", and repeated generic descriptions across masks. These are documentation quality issues, not necessarily programming errors.
- Ring masks are not monotonically ordered by description: AD credits use `0x1`, AD bounces `0x2`, BL credits `0x4`, BL bounces `0x8`, AK `0x10`, and IV `0x20` for several SBOX families. Normalization scripts must preserve these exact values.
- Event family naming differs between ingress and egress starvation: ingress credit starvation uses `RxR_CRD_STARVED` and bounce/credit qualifiers, while egress starvation uses `TxR_STARVED` and ring names only.
- `UNC_S_RxR_CRD_STARVED.IFV` appears immediately before this chunk in the surrounding context, while the visible tail is `UNC_S_RxR_CRD_STARVED.IV`. Cross-checking spelling is needed before any cleanup because `IFV` may be intentional hardware nomenclature or a typo.

## Unresolved Cross-Chunk References

- The opening fields of `UNC_S_RxR_CRD_STARVED.IV` are before line 3921, so this report cannot independently confirm its `BriefDescription` from the requested range alone.
- Earlier chunks are needed to describe the full SBOX `RxR_CRD_STARVED` family, including AD, BL, AK, and `IFV` variants.
- The file-level opening array and any earlier event ordering conventions are outside this chunk.
- Perf's JSON parser, generated pmu-events tables, and Haswell-X uncore PMU runtime driver are outside this data file and must be examined to determine exact acceptance rules for missing `EventCode`, missing `UMask`, and package-level unit matching.
- Intel documentation or neighboring architecture JSON files are needed to verify whether the visible event codes, unit masks, descriptions, and `IFV`/`IV` spellings match the intended Haswell-X hardware definitions.

