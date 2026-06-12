# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b89d8c977bdb_0001: lines 1-5371
- chunk_493b61275c79_0002: lines 5372-10337
- chunk_34bff56506de_0003: lines 10338-11977

## Synthesized Findings

### chunk_b89d8c977bdb_0001 lines 1-5371

# Chunk Research: chunk_b89d8c977bdb_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`
Line range: 1-5371

## Scope

This chunk is the opening portion of the Ice Lake Xeon uncore-cache PMU event JSON table used by Linux perf. It starts the top-level JSON array and contains 499 complete event objects plus the beginning of one additional object. Every complete event in this line range has `Unit: "CHA"`, so the visible records describe uncore caching/home-agent events for the CHA PMU.

The data is declarative. There are no C functions, structs, classes, or executable statements in this source chunk. Its effective API is the perf PMU event JSON schema consumed by `tools/perf/pmu-events/jevents.py` and exposed later through generated `struct pmu_event` tables.

## APIs And Data Defined

- Event records define perf-visible event names in `EventName`, mostly under the `UNC_CHA_*` namespace. `jevents.py` lowercases these names when building `struct pmu_event.name`.
- Hardware encoding fields are primarily `EventCode` and `UMask`. For generated perf events, `jevents.py` turns these into strings such as `event=<code>,umask=<mask>`. `UNC_CHA_CLOCKTICKS` is visible without an `EventCode`, which makes the generator's default event code path relevant for this record.
- `Counter: "0,1,2,3"` appears on every complete object in this chunk and documents valid CHA counter slots for the event.
- `Unit: "CHA"` maps through `jevents.py` to PMU name `uncore_cha`.
- `PerPkg: "1"` appears on every complete object, marking these events as package-scoped in the generated table.
- `Experimental: "1"` is present on 483 of the 499 complete objects. This field is preserved in the JSON source but is not part of the current `struct pmu_event` output attributes in the visible generator code.
- `Deprecated: "1"` is present on 20 complete objects. The generator carries this into `struct pmu_event.deprecated`, and `perf list -j` can print it back as `Deprecated`.
- Descriptive fields are split between `BriefDescription` and `PublicDescription`. The generator maps these to short and long descriptions, trimming trailing punctuation and avoiding duplicate long descriptions.

Major complete event families in this chunk:

- Deprecated 2LM aliases: `UNC_CHA_2LM_NM_INVITOX`, `UNC_CHA_2LM_NM_SETCONFLICTS`, and `UNC_CHA_2LM_NM_SETCONFLICTS2` point users to newer `UNC_CHA_PMM_MEMMODE_*` events.
- CMS credit accounting: `UNC_CHA_AG0_*` and `UNC_CHA_AG1_*` record AD/BL credit acquired and occupancy states for transgress IDs 0-10.
- Basic CHA and CMS timing: `UNC_CHA_CLOCKTICKS` and `UNC_CHA_CMS_CLOCKTICKS`.
- Snoop and request categories: `UNC_CHA_CORE_SNP`, `UNC_CHA_DIRECT_GO`, `UNC_CHA_DIRECT_GO_OPC`, `UNC_CHA_REQUESTS`, and `UNC_CHA_READ_NO_CREDITS`.
- Directory, HITME, and PMM state: `UNC_CHA_DIR_LOOKUP`, `UNC_CHA_DIR_UPDATE`, `UNC_CHA_HITME_*`, `UNC_CHA_PMM_MEMMODE_*`, `UNC_CHA_PMM_QOS`, and `UNC_CHA_PMM_QOS_OCCUPANCY`.
- LLC behavior: `UNC_CHA_LLC_LOOKUP` and `UNC_CHA_LLC_VICTIMS`, with many lookup submasks for data read/code read, local/remote/near-memory/not-near-memory, and cache-state outcomes.
- Ring and pipeline pressure: horizontal/vertical ring in-use, bounce, sink-starved, source-throttle, bypass, distress, egress ordering, OSB, and `UNC_CHA_PIPE_REJECT`.
- RxC queue activity: inserts, occupancy, rejects, and retries for IPQ, IRQ, ISMQ, PRQ, request queue, RRQ, OTHER, and the beginning of WBQ reject families.

## Control Flow

There is no runtime control flow inside this JSON chunk. The relevant build-time and runtime flow is external:

1. `jevents.py` loads this file with Python `json.load()`.
2. Each JSON dictionary is converted into a `JsonEvent`.
3. `JsonEvent` normalizes the event name, maps `Unit: "CHA"` to `uncore_cha`, converts `EventCode` plus nonzero `UMask` into a perf event encoding string, and copies `PerPkg` and `Deprecated`.
4. Generated compact PMU event tables are emitted into perf's generated PMU event C source.
5. perf lookup and display paths use those generated tables for commands such as event lookup and `perf list`.

The order of objects in this file is not the final display/search order by itself. The generator later sorts pending events by PMU and event name before writing table entries.

## State And Data Effects

- This chunk has no mutable program state and performs no direct hardware access.
- Its data affects generated perf metadata for the Ice Lake Xeon model directory. Runtime state changes happen only when users select these generated event encodings and perf programs the matching uncore CHA PMU counters.
- All complete records in this chunk target package-level CHA PMU state through `PerPkg: "1"` and `Unit: "CHA"`.
- Several event groups encode the same `EventCode` with different `UMask` values, creating named subevents over one hardware event select. Correct interpretation depends on preserving each event-name-to-mask pairing.
- Deprecated aliases preserve backward-compatible event names while steering users to newer PMM names in their descriptions.

## Dependencies

- `sources/linux/tools/perf/pmu-events/jevents.py` is the primary generator dependency. It defines how `EventName`, `BriefDescription`, `PublicDescription`, `EventCode`, `UMask`, `Unit`, `PerPkg`, `Deprecated`, and related fields become compact generated event records.
- `sources/linux/tools/perf/pmu-events/pmu-events.h` defines the generated `struct pmu_event` fields that receive this metadata.
- `sources/linux/tools/perf/builtin-list.c` can print generated event metadata back to users, including event names, descriptions, units, and deprecation state.
- The Ice Lake Xeon PMU model directory also contains adjacent event files such as `cache.json`, `memory.json`, `uncore-interconnect.json`, `uncore-memory.json`, and `uncore-power.json`; this file contributes only the uncore-cache/CHA portion.
- Hardware correctness depends on Intel Ice Lake Xeon uncore PMU definitions matching these event select and unit-mask values.

## Risks And Edge Cases

- The requested chunk boundary cuts through a JSON object. Lines 5368-5371 start `UNC_CHA_RxC_WBQ1_REJECT.LLC_OR_SF_WAY`, but its `EventName`, descriptions, `UMask`, `Unit`, closing brace, and following comma continue after line 5371. This line range is not independently parseable JSON.
- `UNC_CHA_CLOCKTICKS` has no visible `EventCode`; because `jevents.py` defaults missing `EventCode` to `event=0`, this is either intentional for this PMU or depends on special handling outside this data file.
- `Experimental` appears frequently but is not in the visible generated `struct pmu_event` attributes. Users of generated perf metadata may not see that distinction unless another path consumes it.
- Many families rely on repeated `EventCode` values with different `UMask` values. A copied or mistyped mask would compile and load but report the wrong hardware condition.
- Deprecated 2LM aliases and newer PMM names coexist in the same chunk. Tooling or documentation that filters deprecated events must preserve the newer replacements.
- Some descriptions appear mechanically generated and include inconsistencies, for example the `UNC_CHA_AG1_BL_CRD_ACQUIRED0.TGR6` and `.TGR7` brief descriptions say transgress 4 and 5 while their event names and masks indicate 6 and 7.
- The final visible object in the chunk is incomplete, so any per-chunk validator must either read beyond the requested range or explicitly tolerate a partial object at the boundary.

## Unresolved Cross-Chunk References

- The `UNC_CHA_RxC_WBQ1_REJECT.LLC_OR_SF_WAY` object starts at line 5368 and completes after this chunk. The rest of the WBQ1 reject set, including `LLC_VICTIM`, `PA_MATCH`, `SF_VICTIM`, and `VICTIM`, is also outside this range.
- Later chunks continue the same top-level JSON array with additional CHA event families, beginning with RxR busy/starved and bypass events immediately after the WBQ reject records.
- The closing `]` for the JSON array is outside this chunk, so whole-file syntax validity can only be established with the remaining line ranges.
- Full model behavior requires merging this chunk with the rest of `uncore-cache.json` and the other Ice Lake Xeon PMU event JSON files in the same directory.
- The actual generated C output is not present in this chunk; it is produced by the perf build using `jevents.py`.


### chunk_493b61275c79_0002 lines 5372-10337

# Chunk Research: chunk_493b61275c79_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`
Line range: 5372-10337

## Scope

This chunk is a middle slice of the Ice Lake Xeon uncore cache PMU event table used by Linux perf's PMU events infrastructure. It is declarative JSON data, not executable code. The visible records describe `UNC_CHA_*` events for the CHA uncore unit: writeback queue rejects, CMS transgress ingress and horizontal egress activity, snoop filter and snoop response activity, transgress-credit stalls, and a large set of Table of Requests (TOR) insert and occupancy filters.

The requested line range is not a standalone JSON fragment. It starts inside the `UNC_CHA_RxC_WBQ1_REJECT.LLC_OR_SF_WAY` object at its `EventName` field; that object's `BriefDescription`, `Counter`, and `EventCode` fields are immediately before line 5372. It ends inside the `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL` object at its `EventName` field; that object's `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit` fields continue after line 10337. Within the requested span, 463 `EventName` fields are visible.

## APIs And Data Defined

- The API surface is a list of perf event definitions consumed by the PMU event table generator and by `perf list`/event lookup paths. Each object names an event through `EventName` and supplies encoding fields such as `EventCode`, `UMask`, `Counter`, `Unit`, and optional descriptive metadata.
- All visible complete events target `Unit: "CHA"` and are mostly package-scoped with `PerPkg: "1"`. Many entries are also marked `Experimental: "1"`, which tells consumers and users that the event is less stable or less generally documented.
- Common fields in this chunk are `BriefDescription`, `PublicDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `UMask`, and `Unit`. No `MetricName`, `MetricExpr`, `ScaleUnit`, `Filter`, `EdgeDetect`, `Invert`, or `SampleAfterValue` fields are visible in the requested range.
- General-purpose CHA counters are represented as `Counter: "0,1,2,3"` for most count events. TOR occupancy events use `Counter: "0"`, reflecting a narrower counter constraint for those encodings.
- `EventCode` values identify the underlying CHA event selector, while `UMask` values select subevents. Simple packet classes use small masks such as `0x1`, `0x2`, `0x4`, `0x8`, `0x10`, `0x40`, and `0x80`; TOR filters use extended masks such as `0xc817fe01`, `0xc8668601`, and related values that encode request source, opcode, hit/miss state, target locality, and memory type.

Major visible event families:

- `UNC_CHA_RxC_WBQ1_REJECT.*` (`EventCode: 0x29`): tail of WBQ reject set 1, including LLC/snoop-filter way conflict, LLC victim, physical-address match, snoop-filter victim, and generic victim cases.
- `UNC_CHA_RxR_BUSY_STARVED.*`, `UNC_CHA_RxR_CRD_STARVED.*`, `UNC_CHA_RxR_BYPASS.*`, `UNC_CHA_RxR_INSERTS.*`, and `UNC_CHA_RxR_OCCUPANCY.*`: CMS transgress ingress starvation, credit starvation, bypass, allocation, and occupancy events. Subevents split AD/BL credited and uncredited traffic plus AK, AKC, IFV, and IV classes.
- `UNC_CHA_SF_EVICTION.*`: snoop filter capacity evictions for E, M, and S state entries.
- `UNC_CHA_SNOOPS_SENT.*`: all, local, remote, broadcast, and directed snoops issued by the home agent.
- `UNC_CHA_SNOOP_RESP.*` and `UNC_CHA_SNOOP_RESP_LOCAL.*`: snoop response classes including `RSPI`, `RSPS`, `RSPIFWD`, `RSPSFWD`, `RSPWB`, `RSPFWD`, `RSPFWDWB`, and conflict responses.
- `UNC_CHA_SNOOP_RSP_MISC.*`: miscellaneous partial-data and M-to-I snoop response classes. Several entries here have only brief descriptions and encoding fields, without `PublicDescription`.
- `UNC_CHA_STALL0_NO_TxR_HORZ_CRD_*` and `UNC_CHA_STALL1_NO_TxR_HORZ_CRD_*`: cycles stalled waiting for horizontal transgress credits, split by AD/BL agent, agent 0/1, and TGR index. The `STALL0` events cover TGR0-TGR7; the `STALL1` events cover TGR8-TGR10.
- `UNC_CHA_TOR_INSERTS.*` (`EventCode: 0x35`): TOR insertion counts across broad classes (`ALL`, `HIT`, `MISS`, `IA`, `IO`, `DDR`, `PMM`, local/remote target) and detailed IA/IO opcode and memory-target filters.
- `UNC_CHA_TOR_OCCUPANCY.*` (`EventCode: 0x36`): per-cycle accumulation of matching TOR entries for a parallel set of filters. These entries use `Counter: "0"` and many share the same extended `UMask` values as corresponding TOR insert events.
- `UNC_CHA_TxR_HORZ_ADS_USED.*`, `UNC_CHA_TxR_HORZ_BYPASS.*`, `UNC_CHA_TxR_HORZ_CYCLES_FULL.*`, and the beginning of `UNC_CHA_TxR_HORZ_CYCLES_NE.*`: CMS horizontal egress anti-deadlock slot use, bypass, full cycles, and not-empty cycles.

## Control Flow

There is no runtime control flow in this chunk. The flow is data-driven:

1. The perf PMU events build tooling reads this JSON file as part of the x86 Ice Lake Xeon event database.
2. Each JSON object is converted into generated C tables or runtime event descriptors.
3. Perf resolves user-facing event names such as `unc_cha_tor_inserts.ia_miss_drd` or their generated aliases to the encoded `EventCode`/`UMask`/counter/unit tuple.
4. At measurement time, perf programs the CHA uncore PMU counter for the selected package/CHA scope and reports the resulting hardware count or occupancy accumulation.

The event families encode relationships that perf itself does not execute as logic. For example, `*_ALL` subevents often document that they are the sum of credited and uncredited forms, and TOR insert and TOR occupancy events intentionally mirror many filter names while differing in event code and counter availability.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The data affects how perf configures uncore PMU MSRs/registers for the CHA unit. Incorrect `EventCode`, `UMask`, `Counter`, or `Unit` data would cause perf to program the wrong hardware event, reject a valid event, or allow an event on an unsupported counter.
- `PerPkg: "1"` affects aggregation semantics: these events are package-level CHA uncore events, not per-thread architectural counters.
- `Experimental: "1"` is part of user-facing state in the event catalog. It can affect documentation, filtering, or expectations about event stability.
- TOR insert events count successful TOR allocations matching a filter. TOR occupancy events accumulate matching valid TOR entries each cycle, so users must interpret them as occupancy/cycle-style quantities rather than simple transaction counts.
- The extended TOR masks are dense semantic encodings. Multiple related aliases intentionally share masks, especially deprecated or renamed streaming-write forms that point to newer WCiL/WCiLF event names.

## Dependencies

- This file depends on the Linux perf PMU event JSON schema used under `tools/perf/pmu-events`. Required field interpretation is defined by perf's event-table tooling, not by this chunk.
- Consumers depend on the x86 uncore PMU support for Ice Lake Xeon and the CHA unit. The `Unit: "CHA"` string must match the unit naming expected by perf's generated tables and uncore driver/event resolver.
- `EventCode`, `UMask`, and `Counter` values depend on Intel's Ice Lake Xeon uncore performance-monitoring specification. The descriptions use Intel protocol terms such as CHA, HA, CMS, TOR, WBQ, snoop filter, AD/AK/AKC/BL/IV rings, IA, IO, DDR, PMM, RFO, DRd, CRd, ItoM, WCiL, and WCiLF.
- Event naming depends on neighboring objects in the same JSON array. Related families before and after this chunk complete partial sets, such as the earlier `WBQ1_REJECT` subevents before line 5372 and the remaining `TxR_HORZ_CYCLES_NE` subevents after line 10337.
- The generated event aliases and formatting used by `perf list` depend on external generation code. This chunk only provides source data; it does not show the generated C representation.

## Risks And Invariants

- JSON object integrity is a key invariant. This requested range starts and ends mid-object, so chunk-local validation will fail unless combined with adjacent chunks.
- Event names must remain stable and unique within the file. Perf users, scripts, and generated aliases rely on exact `EventName` strings.
- `EventCode`/`UMask` pairings are hardware contracts. A small typo in an extended TOR mask can silently measure a different request class.
- Counter restrictions matter. TOR occupancy entries use only counter `0`; broadening them to `0,1,2,3` would misrepresent hardware capabilities.
- `*_ALL` masks are expected to match documented combinations such as credited plus uncredited. Examples visible here include AD all as `0x11` and BL all as `0x44`.
- Some descriptions appear stale or copy-pasted. Examples include snoop response public descriptions that mention `RspI` generically while the subevent is a different response class, and some TOR streaming-write descriptions that say "Data read" while describing WCiL/WCiLF write traffic. Treat descriptions as helpful metadata, but treat encodings as the behaviorally critical fields.
- Several events are explicitly deprecated in `BriefDescription` and refer to newer names, while still carrying usable encodings. Removing them can break users that rely on older event names.
- Some objects omit `PublicDescription`, especially in `UNC_CHA_SNOOP_RSP_MISC.*` and deprecated TOR aliases. Consumers must tolerate optional description fields.
- The file contains non-ASCII replacement-like punctuation in some descriptions outside ordinary code semantics, such as question marks in possessives near snoop filter descriptions. Documentation cleanup should avoid changing event encodings.

## Unresolved Cross-Chunk References

- The full `UNC_CHA_RxC_WBQ1_REJECT.LLC_OR_SF_WAY` object begins before line 5372, so its complete record is resolved only by the previous chunk.
- The `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL` object continues after line 10337, and the remaining horizontal not-empty subevents continue in the next chunk.
- The top-level JSON array opening, earlier cache/CHA event families, and final array closing are outside this requested span.
- The exact perf build-time transformation from this JSON to generated C tables is outside this file chunk.
- Hardware-level semantics for extended TOR `UMask` bitfields, opcode matching (`MATCH_OPC`, `PREMORPH_OPC`), and request-class abbreviations require Intel uncore documentation or other chunks/files; this chunk exposes the encodings but not the decoder.


### chunk_34bff56506de_0003 lines 10338-11977

# Chunk Research: chunk_34bff56506de_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/icelakex/uncore-cache.json`
Line range: 10338-11977

## Scope

This chunk covers the tail of the Ice Lake Xeon uncore cache PMU event JSON file. It begins inside an existing JSON object for `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL` and continues through the final `]` closing the top-level event array. All visible records describe CHA-unit uncore events exposed to Linux perf's pmu-events table generator and runtime event lookup.

The chunk is declarative data, not executable code. Each JSON object is an event descriptor with fields such as `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`. The dominant themes are CMS horizontal egress counters, CMS vertical egress counters, vertical ring utilization counters, writeback push outcomes, memory-controller write-credit stalls, and XPT prefetch traffic/drop counters.

## APIs And Event Surfaces

The externally consumed API surface is the list of `EventName` strings and their associated perf encodings. Every visible complete record has `Unit: "CHA"`, `Counter: "0,1,2,3"`, `Experimental: "1"`, and `PerPkg: "1"` unless noted below. These entries become named perf events for the Ice Lake Xeon CHA PMU.

### Horizontal CMS Transgress/Egress Events

- Lines 10338-10342 complete `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL`, using event code `0xA3` and umask `0x44`. The object begins before the chunk, so its `BriefDescription`, `Counter`, `EventCode`, and `EventName` are cross-chunk context.
- Lines 10345-10374 finish the `UNC_CHA_TxR_HORZ_CYCLES_NE` variants visible in this chunk: `BL_CRD` (`0x40`), `BL_UNCRD` (`0x4`), and `IV` (`0x8`). These count cycles where horizontal transgress buffers are not empty.
- Lines 10378-10473 define `UNC_CHA_TxR_HORZ_INSERTS` variants with event code `0xA1`: `AD_ALL` (`0x11`), `AD_CRD` (`0x10`), `AD_UNCRD` (`0x1`), `AK` (`0x2`), `AKC_UNCRD` (`0x80`), `BL_ALL` (`0x44`), `BL_CRD` (`0x40`), `BL_UNCRD` (`0x4`), and `IV` (`0x8`). These count allocations into horizontal transgress buffers.
- Lines 10477-10572 define `UNC_CHA_TxR_HORZ_NACK` variants with event code `0xA4`: the same AD, AK, AKC, BL, and IV breakdown used by inserts. These count egress packets NACKed onto the horizontal ring.
- Lines 10576-10671 define `UNC_CHA_TxR_HORZ_OCCUPANCY` variants with event code `0xA0`: the same visible AD, AK, AKC, BL, and IV breakdown. These expose occupancy events for horizontal transgress buffers.
- Lines 10675-10748 define `UNC_CHA_TxR_HORZ_STARVED` variants with event code `0xA5`: `AD_ALL`, `AD_UNCRD`, `AK`, `AKC_UNCRD`, `BL_ALL`, `BL_UNCRD`, and `IV`. These count injection starvation when a CMS transgress buffer cannot send to the horizontal ring for a long period.

### Vertical CMS Egress Events

- Lines 10752-10792 define `UNC_CHA_TxR_VERT_ADS_USED` with event code `0x9C` for vertical anti-deadlock-slot usage: `AD_AG0`, `AD_AG1`, `BL_AG0`, and `BL_AG1`.
- Lines 10796-10891 define vertical bypass events split across `UNC_CHA_TxR_VERT_BYPASS` (`0x9D`) for AD, AK, BL, and IV variants and `UNC_CHA_TxR_VERT_BYPASS_1` (`0x9E`) for `AKC_AG0` and `AKC_AG1`.
- Lines 10895-10990 define `UNC_CHA_TxR_VERT_CYCLES_FULL0` (`0x94`) for AD, AK, BL, and IV agent variants plus `UNC_CHA_TxR_VERT_CYCLES_FULL1` (`0x95`) for AKC agent variants. The public descriptions say these count cycles where the vertical egress was "Not Full", despite the event names and brief descriptions saying `FULL`.
- Lines 10994-11089 define `UNC_CHA_TxR_VERT_CYCLES_NE0` (`0x96`) and `UNC_CHA_TxR_VERT_CYCLES_NE1` (`0x97`) for cycles where vertical egress is not empty.
- Lines 11093-11188 define `UNC_CHA_TxR_VERT_INSERTS0` (`0x92`) and `UNC_CHA_TxR_VERT_INSERTS1` (`0x93`) for vertical egress allocations.
- Lines 11192-11287 define `UNC_CHA_TxR_VERT_NACK0` (`0x98`) and `UNC_CHA_TxR_VERT_NACK1` (`0x99`) for vertical egress NACKs.
- Lines 11291-11386 define `UNC_CHA_TxR_VERT_OCCUPANCY0` (`0x90`) and `UNC_CHA_TxR_VERT_OCCUPANCY1` (`0x91`) for vertical egress occupancy.
- Lines 11390-11496 define `UNC_CHA_TxR_VERT_STARVED0` (`0x9A`) and `UNC_CHA_TxR_VERT_STARVED1` (`0x9B`) for vertical egress injection starvation. The final `UNC_CHA_TxR_VERT_STARVED1.TGC` entry uses umask `0x4` but has a brief/public description copied from "AKC - Agent 0".

### Vertical Ring In-Use Events

- Lines 11500-11540 define `UNC_CHA_VERT_RING_AD_IN_USE` with event code `0xB0` and direction/parity variants `DN_EVEN` (`0x4`), `DN_ODD` (`0x8`), `UP_EVEN` (`0x1`), and `UP_ODD` (`0x2`).
- Lines 11544-11584 define `UNC_CHA_VERT_RING_AKC_IN_USE` with event code `0xB4` and the same four direction/parity masks.
- Lines 11588-11628 define `UNC_CHA_VERT_RING_AK_IN_USE` with event code `0xB1` and the same four direction/parity masks.
- Lines 11632-11672 define `UNC_CHA_VERT_RING_BL_IN_USE` with event code `0xB2` and the same four direction/parity masks.
- Lines 11676-11694 define `UNC_CHA_VERT_RING_IV_IN_USE` with event code `0xB3`, only `DN` (`0x4`) and `UP` (`0x1`) variants. Its description says there is only one IV ring and advises combining up/down selections to observe even or odd rings, but no `UP_EVEN`, `DN_EVEN`, `UP_ODD`, or `DN_ODD` event names are present in this chunk.
- Lines 11698-11738 define `UNC_CHA_VERT_RING_TGC_IN_USE` with event code `0xB5` and the same four direction/parity masks used by AD, AKC, AK, and BL.

### Writeback, iMC Credit, And XPT Prefetch Events

- Lines 11742-11760 define `UNC_CHA_WB_PUSH_MTOI.LLC` and `.MEM` with event code `0x56`, distinguishing WbPushMtoI pushes to LLC (`0x1`) from pushes to memory (`0x2`).
- Lines 11764-11909 define `UNC_CHA_WRITE_NO_CREDITS.MC0` through `.MC13` with event code `0x5A`. `MC0`-`MC7` have explicit umasks `0x1` through `0x80`; `MC8`-`MC13` have no visible `UMask` field in this chunk.
- Lines 11912-11974 define `UNC_CHA_XPT_PREF` with event code `0x6f`: `DROP0_CONFLICT` (`0x8`), `DROP0_NOCRD` (`0x4`), `DROP1_CONFLICT` (`0x80`), `DROP1_NOCRD` (`0x40`), `SENT0` (`0x1`), and `SENT1` (`0x10`).

## Control Flow

There is no runtime control flow in this chunk. Control is data-driven:

- Linux perf's pmu-events build tooling parses the top-level JSON array and converts each object into generated event-table data.
- At runtime, perf event lookup matches user-facing `EventName` strings to generated descriptors and programs the CHA PMU using `EventCode`, optional `UMask`, supported counters, package scope, and unit metadata.
- The file ordering groups events by hardware block and event-code family. Consumers should not depend on order for semantics, but merge tooling should preserve order to keep generated tables stable and reviews tractable.
- The range ends at line 11977 with the closing JSON array, so this chunk is the final chunk for this source file.

## State And Data Effects

The chunk defines static PMU metadata. It does not mutate state directly, but it affects generated perf data tables and therefore the encodings users can request by name.

Important data invariants visible in this chunk:

- `Unit` is consistently `CHA`, tying every event to the CHA uncore PMU.
- `Counter` is consistently `0,1,2,3` for complete visible records, so the events are declared available on four programmable CHA counters.
- `PerPkg` is consistently `1`, marking package-level scope rather than per-core scope.
- `Experimental` is consistently `1`, which downstream tooling may expose as experimental metadata.
- `EventCode` groups align with event families: horizontal occupancy/inserts/not-empty/NACK/starved use `0xA0`-`0xA5`; vertical egress uses `0x90`-`0x9E`; vertical ring in-use uses `0xB0`-`0xB5`; WbPushMtoI uses `0x56`; write credit starvation uses `0x5A`; XPT prefetches use `0x6f`.
- Several aggregate "All" variants use bitwise combinations of credited/uncredited masks, such as AD all `0x11` and BL all `0x44`.

## Dependencies

This JSON data depends on the perf pmu-events schema accepted by tools under `sources/linux/tools/perf/pmu-events/`. The schema and generators are outside this chunk, but the visible field names are the standard PMU event descriptor fields consumed by those tools.

Hardware and naming dependencies visible in descriptions include:

- Ice Lake Xeon CHA uncore PMU register semantics for event codes and umasks.
- Common Mesh Stop transgress/egress buffers and horizontal/vertical mesh rings.
- Ring classes named AD, AK, AKC, BL, IV, and TGC.
- Agent suffixes `AG0` and `AG1`, credited/uncredited suffixes, and direction/parity suffixes `UP_EVEN`, `UP_ODD`, `DN_EVEN`, and `DN_ODD`.
- iMC write-credit accounting for memory controller filters `MC0` through `MC13`.
- XPT prefetch path counters for sent traffic and drops caused by conflicts or no credits.

## Risks And Invariants

- The chunk begins mid-object at line 10338. A standalone chunk parser would not see the object opening or the first fields for `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL`; the merged per-file report must resolve that object with the previous chunk.
- The whole file is valid JSON when parsed as a complete document, but this line range alone is not a valid independent JSON document because it starts inside an object.
- `UNC_CHA_TxR_HORZ_STARVED.AD_ALL` and `.AD_UNCRD` both use umask `0x1`; similarly `.BL_ALL` and `.BL_UNCRD` both use `0x4`. The descriptions claim "All == Credited + Uncredited", but no distinct credited horizontal-starvation variants are visible in this chunk. This may be intentional hardware behavior or copied metadata that should be checked against adjacent chunks or vendor source.
- `UNC_CHA_TxR_VERT_CYCLES_FULL0/1` event names and brief descriptions say "Queue Is Full", while the public descriptions say "was Not Full". This wording conflict can mislead users and should be verified against Intel event documentation or neighboring architecture files.
- Several `*_1.AKC_AG1` public descriptions mention "Ring transactions from Agent 0" instead of Agent 1, likely copied text: `VERT_CYCLES_FULL1.AKC_AG1`, `VERT_CYCLES_NE1.AKC_AG1`, `VERT_INSERTS1.AKC_AG1`, and `VERT_OCCUPANCY1.AKC_AG1`.
- `UNC_CHA_TxR_VERT_STARVED1.TGC` has a TGC event name but "AKC - Agent 0" text in both descriptions. That mismatch could be a documentation bug, and the umask `0x4` suggests it is distinct from AKC agent masks.
- `UNC_CHA_WRITE_NO_CREDITS.MC8` through `.MC13` omit `UMask`, unlike `MC0` through `MC7`. If perf's generator requires `UMask` for event filters, these entries may encode only the base event code or rely on implicit behavior. This should be checked against the pmu-events schema and corresponding Intel data.
- Several vertical ring descriptions contain stale platform wording such as "JKT" and phrasing gaps like "We really have two rings in --". These are documentation-quality risks rather than JSON syntax risks, but they affect user-facing help text.
- The event names use mixed capitalization in event codes (`0x6f` lowercase for XPT) while most other event codes are uppercase hex. JSON parsing is unaffected, but generated output comparisons may preserve this textual form.

## Unresolved Cross-Chunk References

- The beginning of `UNC_CHA_TxR_HORZ_CYCLES_NE.BL_ALL` is in the previous chunk. Its complete object should be merged before summarizing the full file.
- Earlier horizontal `CYCLES_NE` variants such as AD, AK, and AKC likely appear before line 10338 and are needed for a full family inventory.
- The top of the file, metadata comments if any, and all earlier event families are outside this range.
- The pmu-events schema, generated C tables, and perf runtime lookup code are outside this chunk; this report infers their role from field names and path conventions.
- Hardware truth for questionable descriptions and missing `UMask` fields requires comparison with Intel uncore event references or related architecture JSON files outside this chunk.

