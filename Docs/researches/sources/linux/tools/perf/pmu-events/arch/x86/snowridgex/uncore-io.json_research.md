# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e817d2aa0ade_0001: lines 1-5318
- chunk_295783b1c2a2_0002: lines 5319-10587
- chunk_aec89a2d4d34_0003: lines 10588-10668

## Synthesized Findings

### chunk_e817d2aa0ade_0001 lines 1-5318

# Chunk Research: chunk_e817d2aa0ade_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json`
Line range: 1-5318

## Scope

This chunk is the first half of the Snow Ridge X uncore IO PMU event JSON table. It opens the top-level JSON array at line 1 and contains 429 visible `EventName` entries through the start of `UNC_M2P_AG0_AD_CRD_ACQUIRED1.TGR9` at the chunk boundary. The chunk is data-only: it declares perf PMU event and metric metadata, not C functions or executable control flow.

The dominant unit is `IIO` for integrated IO events, with `iio_free_running` freerun counters near the top and the beginning of `M2PCIe` credit events at the end. All entries are per-package (`PerPkg: "1"`) where that field is present.

## APIs and Data Surface

- Top-level schema fields used throughout this chunk are `EventName`, `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and, on many IO events, `PortMask` and `FCMask`.
- The first two entries expose metric aliases `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE`. Their `MetricExpr` fields aggregate four `UNC_IIO_DATA_REQ_OF_CPU.*.PART0` through `PART3` events, apply `Filter: "ch_mask=0x1f"`, and use `ScaleUnit: "4Bytes"`.
- Freerun events include `UNC_IIO_BANDWIDTH_IN.PART0_FREERUN` through `PART7_FREERUN` and `UNC_IIO_CLOCKTICKS_FREERUN`, all with `EventCode: "0xff"` and `Unit: "iio_free_running"`.
- Regular IIO programmable events cover:
  - Clockticks and PCIe completion buffer inserts/occupancy.
  - CPU-to-IO and IO-to-CPU request/data/transaction families, split by request type (`CFG_READ`, `CFG_WRITE`, `IO_READ`, `IO_WRITE`, `MEM_READ`, `MEM_WRITE`, `PEER_READ`, `PEER_WRITE`, `ATOMIC`, `CMPD`, `MSG`), direction (`BY_CPU` vs `OF_CPU`), and target (`PART0`-`PART7`, `IOMMU0`, `IOMMU1`).
  - Inbound arbitration request/won selectors, outstanding request counters, target-matched request counters, outbound issued request counters, PCIe completion request classes, and symbol-time/PWT occupancy events.
  - IOMMU event groups for lookup hits/misses, page-walk cache/cache-fill activity, interrupt/context cache events, and invalidation counts.
  - Mask-match helper events for AND/OR combinations of bus filters.
- The first `M2PCIe` events begin at line 5202. This chunk contains `UNC_M2P_AG0_AD_CRD_ACQUIRED0.TGR0` through `.TGR7`, `UNC_M2P_AG0_AD_CRD_ACQUIRED1.TGR10`, `.TGR8`, and the opening part of `.TGR9`.

## Control Flow

There is no runtime control flow in this source. The practical flow is the build-time data path:

1. `tools/perf/pmu-events/jevents.py` parses each JSON object.
2. `EventCode` becomes the base `event=...` selector unless an alternate config field is present.
3. Event attributes are appended from JSON fields: `PortMask` maps to `ch_mask=`, `FCMask` maps to `fc_mask=`, and `UMask` maps to `umask=`.
4. `Filter` is appended verbatim after generated fields, which matters for the two `LLC_MISSES.PCIE_*` metrics because their filter also sets `ch_mask`.
5. `MetricExpr` is parsed by the perf metric parser and simplified for generated metric tables.

Within the data itself, there is a repeated hardware taxonomy rather than branching logic: each event family enumerates the same semantic counter over IIO ports `PART0`-`PART7` and/or IOMMU targets, with `PortMask` selecting the lane/slot or IOMMU path and `UMask` selecting the request class.

## State and Semantics

The state modeled is uncore hardware counter selection state:

- `Counter` constrains which programmable counters can count the event. Most IIO events allow `0,1,2,3`; freerun bandwidth parts bind to fixed counters `1`-`8`, and freerun clockticks bind to counter `0`.
- `EventCode` selects the event group. Reused groups include `0xc0` for `UNC_IIO_DATA_REQ_BY_CPU`, `0x83` for `UNC_IIO_DATA_REQ_OF_CPU`, `0xc1` for `UNC_IIO_TXN_REQ_BY_CPU`, and `0x84` for `UNC_IIO_TXN_REQ_OF_CPU`.
- `UMask` selects sub-events inside a group, for example memory read/write, peer read/write, atomic, completion-with-data, message, or target class.
- `PortMask` selects PCIe parts/lanes or IOMMU targets. Visible conventions include `0x01` through `0x80` for `PART0`-`PART7`, `0x100` for `IOMMU0`, `0x200` for `IOMMU1`, and `0xff` for all parts.
- `FCMask` appears heavily on IIO fabric/request events and is emitted as `fc_mask` by perf's generator.
- `Experimental: "1"` marks many low-level events as experimental, while several aggregate/standard-looking part events omit it.

The public descriptions also encode platform topology assumptions: port masks are tied to x16/x8/x4 card lane and slot mappings. Those strings are user-facing perf descriptions, not comments.

## Dependencies

- This file depends on perf's PMU event JSON contract, especially the parser/generator in `sources/linux/tools/perf/pmu-events/jevents.py`.
- The x86 mapfile maps Snow Ridge X CPUs (`GenuineIntel-6-86`) to the `snowridgex` event directory, so these events become model-specific perf PMU data for that CPU family.
- Generated PMU names depend on `Unit`: unknown units are converted to `uncore_<lowercase unit>`, so visible units become `uncore_iio`, `uncore_iio_free_running`, and `uncore_m2pcie`.
- Metric aliases depend on event names defined later in this same file/chunk: `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE` reference `UNC_IIO_DATA_REQ_OF_CPU.MEM_READ.PART0`-`PART3` and `UNC_IIO_DATA_REQ_OF_CPU.MEM_WRITE.PART0`-`PART3`.
- The JSON descriptions assume hardware counter definitions for Snow Ridge X IIO, IOMMU, PCIe, and M2PCIe blocks. The chunk does not define those hardware registers; it only names the encodings perf should program.

## Risks

- The assigned line range is not a standalone valid JSON document. It opens an array but does not close it, and the final object crosses the chunk boundary.
- A parser or report merger that treats this chunk alone as complete JSON will fail or miss fields after line 5318.
- `EventCode` casing is inconsistent (`0xC0` and `0xc0`, for example). Numeric parsing handles this, but text-based tooling should normalize values before comparison.
- `PortMask` is emitted as `ch_mask`, and `Filter` may also contain `ch_mask`. The two `LLC_MISSES.PCIE_*` metric entries contain both `PortMask: "0x01"` and `Filter: "ch_mask=0x1f"`, so generated event strings may contain overlapping channel mask settings unless the generator or consumer resolves them deliberately.
- Many events are marked `Experimental`; user-facing tools may hide, label, or treat them differently.
- Several names and descriptions differ only by direction (`BY_CPU` vs `OF_CPU`) and by units (`DWs` for data request bandwidth versus `64B cache line requests` for transaction counts). Mixing these in metrics would produce wrong units.
- The M2PCIe transgress numbering is not sorted naturally: `TGR10` appears before `TGR8` and `TGR9` in the `ACQUIRED1` group. Consumers should not assume lexical or source order equals numeric order.

## Unresolved Cross-Chunk References

- `UNC_M2P_AG0_AD_CRD_ACQUIRED1.TGR9` begins at lines 5312-5318, but its `PublicDescription`, `UMask`, `Unit`, and closing brace are on lines 5319-5322 outside the requested range.
- The rest of the `M2PCIe` event families, starting with `UNC_M2P_AG0_AD_CRD_OCCUPANCY0.TGR0`, are outside this chunk.
- The top-level JSON array closes after this chunk, so whole-file validation depends on later lines.
- Metrics at the top reference underlying `UNC_IIO_DATA_REQ_OF_CPU.*.PART*` events within this chunk, but any aggregate metrics over `PART4`-`PART7` or later M2PCIe credit families would need the remaining chunks.


### chunk_295783b1c2a2_0002 lines 5319-10587

# Chunk Research: chunk_295783b1c2a2_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json`
Line range: 5319-10587

## Scope

This chunk is a middle slice of the Snow Ridge X uncore I/O PMU event table. It covers only JSON event data, not executable code. The visible records all target `Unit: "M2PCIe"`, which perf's `jevents.py` maps to the generated PMU name `uncore_m2pcie`.

The requested line range intersects 489 event objects: 487 are complete inside the chunk, one starts before line 5319, and one continues after line 10587. The leading partial object is `UNC_M2P_AG0_AD_CRD_ACQUIRED1.TGR9` from lines 5312-5322; only its tail is visible here. The trailing partial object is `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN` from lines 10580-10590; its final fields are outside the requested range.

## APIs And Data Defined

- The API surface is a list of perf JSON event descriptors consumed by `tools/perf/pmu-events/jevents.py` and emitted into generated `pmu-events.c` tables.
- Every visible event has `EventName`, `EventCode`, `BriefDescription`, `Counter`, `PerPkg`, and `Unit`. Most also have `UMask`, `PublicDescription`, and `Experimental`.
- `Unit: "M2PCIe"` selects the uncore M2PCIe PMU namespace. `PerPkg: "1"` marks every visible event as package scoped.
- Most events use `Counter: "0,1,2,3"`. Twelve visible events use `Counter: "0,1"`: the five `UNC_M2P_P2P_CRD_OCCUPANCY.*` events, `UNC_M2P_TxC_CREDITS.PRQ`, and six `UNC_M2P_TxC_CYCLES_NE.*` events.
- Almost all visible records are marked `Experimental: "1"`. The two clock events, `UNC_M2P_CLOCKTICKS` and `UNC_M2P_CMS_CLOCKTICKS`, omit `Experimental`.
- The visible event-code range is broad, from `0x01` through `0xe6`, with dense repeated families around CMS agent credits, Rx/Tx ring queues, P2P credits, stalls, starvation, ring usage, and distress conditions.

Major event families in this chunk:

- Lines 5312-6169: CMS agent 0/1 AD and BL credit acquire/occupancy events, split across transgress selectors `TGR0` through `TGR10`. Most `0` event-code groups cover `TGR0`-`TGR7`; paired `1` event-code groups cover `TGR8`, `TGR9`, and `TGR10`.
- Lines 6170-6185: M2P and CMS clocktick events.
- Lines 6186-7776: receive-side cycles/inserts, IIO credits, local/remote shared and dedicated P2P credit movement, P2P occupancy, and horizontal/vertical ring bounce or sink-starvation summaries.
- Lines 7777-8732: RxR busy starvation, bypass, credit starvation, inserts, and occupancy groups, using subselectors such as `AD_ALL`, `AD_CRD`, `AD_UNCRD`, `AK`, `AKC_UNCRD`, `BL_ALL`, `BL_CRD`, `BL_UNCRD`, `IV`, and one standalone `UNC_M2P_RxR_CRD_STARVED_1`.
- Lines 8733-10425: TxC and TxR credit, cycle, insert, occupancy, bypass, NACK, ADS-used, stall, and injection-starvation events for horizontal and vertical ring traffic.
- Lines 10426-10590: vertical ring in-use events for AD, AKC, AK, and the beginning of BL ring directions/parity.

## Control Flow

There is no runtime control flow in this JSON file. The build-time control flow is data driven:

1. The perf build reads this JSON through `jevents.py`.
2. Each object is converted to a `JsonEvent`.
3. `EventCode` becomes an `event=<value>` term.
4. Nonzero `UMask` becomes `umask=<value>`.
5. `Unit: "M2PCIe"` is converted to `uncore_m2pcie`.
6. Optional fields such as `PerPkg`, descriptions, and `Experimental` are stored in generated event metadata.

At perf runtime, users address these descriptors by event name, and perf resolves them against the `uncore_m2pcie` PMU. The hardware selection is governed by the encoded event code, umask, counter mask availability, package scope, and any kernel uncore driver constraints for this PMU.

## State And Data Effects

- The chunk has no mutable program state. It declares static metadata for perf's event tables.
- The hardware state observed by these events is M2PCIe/CMS uncore state: credit acquisition and occupancy, P2P credit return/take/wait paths, IIO credit use/acquire/reject, RxC/RxR and TxC/TxR queue activity, ring occupancy, ring bypass/NACK/starvation, distress assertions, and egress ordering.
- Many event families encode logical subchannels through `UMask` bits. Single-bit masks such as `0x1`, `0x2`, `0x4`, and `0x8` select one lane/class, while aggregate masks such as `0x11` and `0x44` represent combined classes like `AD_ALL` and `BL_ALL`.
- The transgress-indexed events rely on a visible invariant: `TGR0`-`TGR7` generally use masks `0x1` through `0x80`, while `TGR8`, `TGR9`, and `TGR10` use a following event code with masks `0x1`, `0x2`, and `0x4`.
- Descriptions distinguish event meaning even when naming is mechanically regular: acquired versus occupancy credits, cycles not empty versus cycles full, inserts versus occupancy, credit starvation versus busy starvation, and sink starvation versus source throttling.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` parses this JSON, canonicalizes numeric strings, maps `Unit` to PMU names, and builds generated event strings.
- `sources/linux/tools/perf/pmu-events/Build` drives generation of `pmu-events.c` from PMU JSON files during the perf build.
- Runtime lookup and display depend on perf's generated PMU event tables, including headers under `sources/linux/tools/perf/pmu-events/` and consumers in `sources/linux/tools/perf/util/pmu.c`, `util/metricgroup.h`, and `builtin-list.c`.
- The file's model placement under `arch/x86/snowridgex/` depends on the x86 PMU mapfile machinery outside this chunk to select these events for Snow Ridge X systems.
- Hardware interpretation depends on the Linux uncore PMU driver exposing a compatible `uncore_m2pcie` PMU with counters matching these event codes and masks.

## Risks And Invariants

- JSON syntax is cross-object fragile. Because this range starts and ends inside objects, chunk-local validation must not treat the requested slice as standalone JSON.
- `EventName` strings are API names. Renaming, changing case, or changing suffixes such as `.TGR10`, `.AD_ALL`, `.BL_UNCRD`, `.DN_EVEN`, or `.UP_ODD` can break user commands, metrics, tests, or documentation references.
- `EventCode` and `UMask` pairs are the hardware contract. A typo can produce a valid generated perf event that counts the wrong hardware signal.
- Aggregated umasks are intentional. Values such as `0x11` for `AD_ALL` and `0x44` for `BL_ALL` should not be normalized to single-bit masks.
- Some records intentionally omit `UMask`, including clocktick events and `UNC_M2P_RxR_CRD_STARVED_1`. `jevents.py` will omit the `umask=` term when the field is absent.
- The repeated transgress families have non-numeric ordering in places: `TGR10` appears before `TGR8` and `TGR9` in several `*1` groups. Consumers should not infer sorted display order from numeric suffixes.
- There are visible description inconsistencies, notably `UNC_M2P_TxR_VERT_STARVED1.TGC` having a brief/public description that says `AKC - Agent 0`. This may be inherited source data, but it is a documentation risk.
- The trailing partial `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN` cannot be fully audited from this chunk; its `UMask` and closing object syntax are outside the range.

## Unresolved Cross-Chunk References

- Lines before 5319 contain the beginning of `UNC_M2P_AG0_AD_CRD_ACQUIRED1.TGR9` and earlier M2PCIe/IIO events, including the start of the CMS Agent0 AD acquired family.
- Lines after 10587 contain the end of `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN`, the remaining `UNC_M2P_VERT_RING_BL_IN_USE.UP_ODD`, vertical IV ring events, and the end of the JSON array.
- The x86 `mapfile.csv` selection that binds `snowridgex` JSON to CPU model identifiers is outside this chunk.
- The generated `pmu-events.c` output is not in this source slice, so exact generated struct layout and final string escaping are inferred from `jevents.py`.
- Hardware-level definitions for M2PCIe event semantics, valid counter constraints, and any errata are not present in this JSON chunk.


### chunk_aec89a2d4d34_0003 lines 10588-10668

# Chunk Research: chunk_aec89a2d4d34_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-io.json`
Line range: 10588-10668

## Scope

This chunk is the tail of the Snow Ridge X uncore I/O PMU event JSON table. It contains declarative event metadata consumed by Linux `perf` tooling; it does not define executable code, functions, classes, or runtime control structures.

The range starts inside the previous event object at the final fields of `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN`, then contains complete event objects for one BL vertical-ring event, two IV vertical-ring events, and four TGC vertical-ring events. It ends with the closing `]` for the top-level JSON array.

## APIs And Data Defined

- The public data API is the set of JSON event records recognized by the perf PMU event table generator and runtime event lookup. Each complete record maps a symbolic `EventName` to hardware selector fields and user-facing descriptions.
- The carried-in partial record at lines 10588-10590 is the end of `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN` from the preceding chunk. Visible fields are `UMask: "0x1"` and `Unit: "M2PCIe"`.
- `UNC_M2P_VERT_RING_BL_IN_USE.UP_ODD` uses `EventCode: "0xb2"`, `UMask: "0x2"`, `Counter: "0,1,2,3"`, `Unit: "M2PCIe"`, `PerPkg: "1"`, and `Experimental: "1"`. It counts cycles where the vertical BL ring is in use at this ring stop for the up/odd direction-selection case.
- `UNC_M2P_VERT_RING_IV_IN_USE.DN` uses `EventCode: "0xb3"` and `UMask: "0x4"` for down-direction IV-ring use.
- `UNC_M2P_VERT_RING_IV_IN_USE.UP` uses `EventCode: "0xb3"` and `UMask: "0x1"` for up-direction IV-ring use.
- `UNC_M2P_VERT_RING_TGC_IN_USE.DN_EVEN` uses `EventCode: "0xb5"` and `UMask: "0x4"` for down/even TGC-ring use.
- `UNC_M2P_VERT_RING_TGC_IN_USE.DN_ODD` uses `EventCode: "0xb5"` and `UMask: "0x8"` for down/odd TGC-ring use.
- `UNC_M2P_VERT_RING_TGC_IN_USE.UP_EVEN` uses `EventCode: "0xb5"` and `UMask: "0x1"` for up/even TGC-ring use.
- `UNC_M2P_VERT_RING_TGC_IN_USE.UP_ODD` uses `EventCode: "0xb5"` and `UMask: "0x2"` for up/odd TGC-ring use.
- Every complete event in this chunk is package-scoped (`PerPkg: "1"`), marked experimental, and restricted to M2PCIe counters `0,1,2,3`.

## Control Flow

There is no direct control flow in this JSON range. The effective control flow is external:

- Perf build tooling parses this JSON array as architecture-specific PMU event metadata.
- Generated or loaded perf event tables expose the `EventName` strings to users and map them to the `EventCode`, `UMask`, `Unit`, counter constraints, and package-scoping attributes.
- At runtime, a perf command selecting one of these names resolves the JSON metadata into an uncore M2PCIe PMU event encoding, schedules it on one of counters 0-3, and reads the hardware counter.
- The descriptions document interpretation rather than execution. BL and TGC events distinguish up/down direction and even/odd ring selection; IV events expose only up/down masks and state that even/odd monitoring requires combining direction selections with adjacent event variants.

## State And Data Effects

- This chunk has no mutable program state and no side effects by itself.
- The records describe hardware counter state sampled by the M2PCIe uncore PMU. Selected events count cycles in which vertical BL, IV, or TGC rings are being used at a ring stop.
- The counted condition includes packets passing by and packets being sunk at the ring stop, but excludes packets being sent from the ring stop.
- The `Counter: "0,1,2,3"` field constrains scheduling to the four M2PCIe programmable counters known to this PMU unit.
- `PerPkg: "1"` means the events are package-level uncore measurements, not per-core events.
- `Experimental: "1"` signals these event definitions may be less stable or less generally supported than non-experimental perf events.
- The final `]` at line 10668 closes the top-level list, so any following consumer expects no more Snow Ridge X uncore I/O event records in this file.

## Dependencies

- The schema depends on Linux perf PMU event JSON conventions: fields such as `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, `PerPkg`, and `Experimental` must be understood by the perf event table generator and lookup code.
- The `Unit: "M2PCIe"` value depends on corresponding Snow Ridge X uncore PMU unit definitions, including counter availability and PMU naming in `counter.json` and perf's uncore discovery/support code.
- The event encodings depend on Snow Ridge X hardware definitions for M2PCIe vertical ring occupancy/use events. Perf only transports the `EventCode`/`UMask` pair; semantic correctness depends on Intel uncore documentation or source data used to generate this JSON.
- The BL/TGC public descriptions depend on ring topology concepts outside this chunk: clockwise/counter-clockwise rings, left/right side interpretation of UP and DN, first-half versus second-half CBo placement, and CBo identity.
- The IV descriptions refer to `UP_EVEN`, `DN_EVEN`, `UP_ODD`, and `DN_ODD` monitor combinations even though this chunk only contains `UP` and `DN` IV event names. That mapping must be reconciled with adjacent chunks or source documentation.
- JSON validity depends on the preceding chunk supplying the start of the partially visible `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN` object and on this chunk's final array close matching the opening `[` at the start of the file.

## Risks And Invariants

- Event names are user-facing perf selectors. Renaming `UNC_M2P_VERT_RING_*` strings, changing suffixes, or altering case would break scripts and documentation that select these events by name.
- The `EventCode` and `UMask` pair is the critical hardware ABI. Copy/paste errors between up/down or even/odd variants would silently count a different physical ring path while leaving descriptions plausible.
- BL and TGC variants use the same direction/parity mask pattern: `UP_EVEN=0x1`, `UP_ODD=0x2`, `DN_EVEN=0x4`, `DN_ODD=0x8`. The visible TGC records preserve this invariant, and the partially visible BL `UP_EVEN` plus complete BL `UP_ODD` align with it.
- IV variants are different: only `UP=0x1` and `DN=0x4` are visible. The public text still discusses even/odd selection combinations, which is a documentation risk if users expect event names that are not present in this range.
- All complete records share `Counter: "0,1,2,3"`, `Unit: "M2PCIe"`, `PerPkg: "1"`, and `Experimental: "1"`. A single inconsistent field would change scheduling, scope, or stability expectations for one variant.
- The public descriptions contain inherited formatting and wording issues, including missing spaces after periods (`stop.We`), double spaces, and references such as "two rings in JKT" in a Snow Ridge X file. These do not break JSON parsing but can confuse generated documentation and users.
- Because this chunk ends the JSON array, a missing comma before an earlier object or an extra comma after the final object would invalidate the whole file. The visible tail correctly has commas between objects and no trailing comma before `]`.

## Unresolved Cross-Chunk References

- The beginning of `UNC_M2P_VERT_RING_BL_IN_USE.UP_EVEN` is before line 10588; this chunk only sees its `UMask` and `Unit`.
- The complete BL event group likely includes `DN_EVEN`, `DN_ODD`, and `UP_EVEN` records before this range. Their descriptions and masks are needed to verify the full BL mask matrix.
- The IV public descriptions refer to even/odd monitoring combinations using `UP_EVEN`, `DN_EVEN`, `UP_ODD`, and `DN_ODD`, but only `UP` and `DN` IV event names are visible here.
- The top-level JSON array opening and all earlier uncore I/O event records are outside this chunk.
- The perf code that parses these fields, resolves `M2PCIe`, enforces `Counter` constraints, and interprets `Experimental`/`PerPkg` is outside this source slice.

