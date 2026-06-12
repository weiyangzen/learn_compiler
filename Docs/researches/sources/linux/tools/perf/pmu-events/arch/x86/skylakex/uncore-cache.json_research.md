# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_56be2da0f398_0001: lines 1-5913
- chunk_af532fe5d922_0002: lines 5914-12894
- chunk_c2d43d3eb2a5_0003: lines 12895-12923

## Synthesized Findings

### chunk_56be2da0f398_0001 lines 1-5913

# Chunk Research: chunk_56be2da0f398_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`
Line range: 1-5913

## Scope

This chunk is the opening slice of the Skylake-X perf PMU event JSON for uncore cache/home-agent events. It begins the top-level JSON array and contains event descriptor objects for `UNC_CHA_*` events through `UNC_CHA_TxR_VERT_CYCLES_NE.BL_AG0`; the last visible object is incomplete because line 5913 stops after its `PublicDescription` and its `UMask`, `Unit`, closing brace, and comma continue in the next chunk.

The range is data-only JSON, not executable C or Python. Its records are consumed by `tools/perf/pmu-events/jevents.py` to generate `pmu-events.c`, which is compiled into perf and later surfaced by `perf list`, event parsing, and Python bindings.

## APIs And Data Defined

- The public API surface is the event-name catalog in the `EventName` fields. In this chunk there are 550 visible `EventName` entries across 88 event-name families.
- All visible events target the `CHA` unit. `jevents.py` maps JSON `Unit: "CHA"` to Linux PMU name `uncore_cha`, so these names become uncore CHA aliases rather than core CPU aliases.
- Most records share the same schema: `BriefDescription`, `Counter`, `EventCode`, `EventName`, optional `Experimental`, `PerPkg`, optional `PublicDescription`, optional `Filter`, optional `Deprecated`, `UMask`, and `Unit`.
- Most events are package-scoped via `PerPkg: "1"`. Most use programmable counters `0,1,2,3`; TOR occupancy events use `Counter: "0"` because occupancy is constrained to counter 0.
- The common hardware encoding is `EventCode` plus `UMask`. `jevents.py` converts these into generated event strings such as `event=0x34,umask=0x11`, with optional `Filter` appended as extra config.
- `UNC_CHA_CLOCKTICKS` has no explicit `EventCode` in this slice; it is still a named event descriptor and relies on generator handling for well-known or default event encodings.
- `Experimental: "1"` appears on most entries, marking them experimental in generated metadata. A minority of events, such as selected directory and snoop families, omit it.
- `Deprecated: "1"` appears on several TOR insert/occupancy aliases, especially old IPQ/RRQ/WBQ/local/remote aggregate names. These remain listed but should be treated as compatibility aliases.

Major visible event families include:

- CMS agent credit accounting: `UNC_CHA_AG0_*` and `UNC_CHA_AG1_*` AD/BL credit acquired and occupancy events, split by transgress `TGR0` through `TGR5`.
- CHA bypass, clock, and power/maintenance counters: `UNC_CHA_BYPASS_CHA_IMC`, `UNC_CHA_CLOCKTICKS`, `UNC_CHA_CMS_CLOCKTICKS`, `UNC_CHA_CORE_PMA`, and `UNC_CHA_COUNTER0_OCCUPANCY`.
- Snoop, directory, HITME, and LLC behavior: `UNC_CHA_CORE_SNP`, `UNC_CHA_DIR_LOOKUP`, `UNC_CHA_DIR_UPDATE`, `UNC_CHA_HITME_*`, `UNC_CHA_LLC_LOOKUP`, and `UNC_CHA_LLC_VICTIMS`.
- Ring and mesh state: horizontal/vertical ring in-use events, ring bounce/starvation/throttle events, RxC/RxR queue inserts, rejects, retries, occupancy, bypass, and credit-starvation events.
- Memory and IO request tracking: `UNC_CHA_IMC_READS_COUNT`, `UNC_CHA_IMC_WRITES_COUNT`, `UNC_CHA_READ_NO_CREDITS`, `UNC_CHA_REQUESTS`, `UNC_CHA_IODC_*`, and `UNC_CHA_SF_EVICTION`.
- TOR transaction tracking: `UNC_CHA_TOR_INSERTS` and `UNC_CHA_TOR_OCCUPANCY`, with variants for IA, IO, IPQ, IRQ, PRQ, RRQ, WBQ, hit/miss, local/remote, request type, and several `config1=...` filters.
- Transgress egress tracking: `UNC_CHA_TxR_HORZ_*` families and the start of `UNC_CHA_TxR_VERT_*` families for ADS use, bypass, queue full/not-empty cycles, inserts, NACKs, occupancy, and starvation.

## Control Flow

There is no runtime control flow inside this JSON chunk. The effective build-time flow is:

1. The perf build rule runs `pmu-events/jevents.py` over `pmu-events/arch`.
2. `JsonEvent` instances read each object, lowercase `EventName`, normalize descriptions, map `Unit` to a PMU name, and construct event encodings from `EventCode`, `UMask`, and optional `Filter`.
3. Generated `pmu-events.c` stores `struct pmu_event` tables for the Skylake-X model.
4. Runtime perf code searches the generated tables for matching CPU/PMU mappings and exposes the names through `perf list`, event lookup, and Python dictionary conversion.

This chunk influences runtime behavior indirectly: selecting an event name such as `uncore_cha/event=...,umask=.../` depends on the generated record created from this JSON data.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Generated events configure uncore CHA PMU counters. At measurement time they affect perf event attributes, not kernel data structures in this source file.
- `PerPkg: "1"` tells perf metadata consumers that aggregation is package-level.
- `Counter` constrains legal counter assignment. The `UNC_CHA_TOR_OCCUPANCY.*` family's `Counter: "0"` is a hardware constraint that tools must preserve to avoid invalid scheduling.
- `Filter` values such as `config1=0x40233`, `config1=0x40433`, `config1=0x4b233`, `config1=0x4b433`, `config1=0x4b033`, `config1=0x40033`, `config1=0x49033`, and `config1=0x43C33` carry extra TOR match qualifications beyond the base event/umask.
- Public descriptions encode important semantic constraints, for example LLC lookup events require specific FMESI/state-selection behavior and TOR occupancy is accumulated per cycle rather than counted per insertion.

## Dependencies

- `sources/linux/tools/perf/pmu-events/Build` invokes `jevents.py` to generate `pmu-events.c` from JSON inputs under `pmu-events/arch`.
- `sources/linux/tools/perf/pmu-events/jevents.py` defines the parser and field mapping used by these records, including `unit_to_pmu("CHA") -> "uncore_cha"`.
- `sources/linux/tools/perf/pmu-events/README` documents the generated `pmu-events.c` and `pmu_events_map` flow that turns JSON event files into compiled perf tables.
- `sources/linux/tools/perf/pmu-events/arch/x86/mapfile.csv` maps x86 CPU identifiers to model directories such as `skylakex`; that mapping decides when this file is used.
- `sources/linux/tools/perf/builtin-list.c` and `sources/linux/tools/perf/util/python.c` expose generated fields such as `EventName`, `Unit`, `BriefDescription`, `PublicDescription`, and metric/event metadata to users.
- Kernel PMU support for the `uncore_cha` PMU must exist at runtime; this JSON file supplies names and encodings, not the PMU driver.

## Risks And Invariants

- JSON validity is file-level, not chunk-level. This requested range starts a top-level array and ends inside an object, so validating only lines 1-5913 will report a syntax error even if the full file is valid.
- Event names are stable user-facing aliases. Renaming suffixes such as `.TGR0`, `.IA_MISS_DRD`, `.BL_CRD`, or `.AD_AG0` can break scripts that call `perf stat -e` by name.
- `EventCode`/`UMask` pairings must remain exact. Many adjacent records differ only by one mask bit; a copy/paste error can silently count a different transaction class.
- `Counter: "0"` on TOR occupancy events is a hardware scheduling invariant. Generalizing it to `0,1,2,3` would make perf accept invalid or misleading measurements.
- Deprecated entries should not be removed casually because they may preserve compatibility for old event names, but new documentation should prefer the replacement names mentioned in descriptions.
- `Filter` values are opaque config encodings in this source. They need cross-checking against Intel CHA filter-register documentation or adjacent model files before edits.
- Several descriptions contain apparent wording issues or truncation-like text, for example vertical full-cycle descriptions saying "Not Full" and repeated TOR text ending mid-sentence in some visible records. These may reflect upstream data and should not be "fixed" without source confirmation.
- The family naming is not perfectly uniform: `UNC_CHA_AG1_BL_CREDITS_ACQUIRED` uses `CREDITS` while nearby AG0 names use `CRD`. Consumers may rely on the existing spelling.

## Unresolved Cross-Chunk References

- The object beginning at line 5906 for `UNC_CHA_TxR_VERT_CYCLES_NE.BL_AG0` continues after line 5913; its `UMask`, `Unit`, closing brace, and subsequent records are outside this chunk.
- The rest of the `UNC_CHA_TxR_VERT_CYCLES_NE` family, including `BL_AG1` and `IV`, is outside this chunk, followed by later vertical inserts/NACK/occupancy/starvation families and additional uncore-cache content.
- Full JSON array closure and any trailing event families are outside this range, so duplicate-name and full-file schema validation require later chunks.
- Runtime interpretation of `config1` filters, TOR request type encodings, and CHA filter bitfields depends on hardware documentation and perf uncore driver behavior not present in this JSON chunk.
- Cross-model consistency with neighboring x86 PMU event directories such as other Skylake/Cascade Lake variants is not visible here and must be checked separately before changing encodings or descriptions.


### chunk_af532fe5d922_0002 lines 5914-12894

# Chunk Research: chunk_af532fe5d922_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`
Line range: 5914-12894

## Scope

This chunk is a large middle-to-end slice of the Skylake-X uncore cache PMU event catalog used by `tools/perf/pmu-events`. The file is a JSON array of event description objects, not executable code. This range overlaps 640 event objects: 638 complete objects plus two boundary-cut objects. The chunk starts inside `UNC_CHA_TxR_VERT_CYCLES_NE.BL_AG0` with only its `UMask` and `Unit` fields visible, then continues through CHA vertical egress, UPI credits, ring usage, XSNP responses, legacy `UNC_C_*` aliases, and a very large deprecated `UNC_H_*` alias block. It ends inside the deprecated `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE` object after its `EventCode` field.

The whole source file validates as JSON, but the requested line range alone is not a standalone JSON document because the first and last objects are partial.

## APIs And Data Defined

The exported API surface is the set of symbolic perf event aliases encoded by `EventName`. `jevents.py` lowercases each `EventName`, converts `EventCode` plus nonzero `UMask` into an event encoding string such as `event=0x93,umask=0x40`, maps `Unit: "CHA"` through `unit_to_pmu()`, and carries description/status fields into generated `pmu-events.c` tables.

Fields visible in this chunk include:

- `EventName`: the symbolic alias users can pass to perf, after lowercasing in generated tables.
- `EventCode` and `UMask`: the raw uncore event selector and unit mask that become perf config terms.
- `Unit: "CHA"`: all visible events target the CHA uncore PMU.
- `Counter: "0,1,2,3"`: events are described as usable on CHA counters 0 through 3.
- `PerPkg: "1"`: package-level aggregation metadata.
- `Experimental: "1"`: present on most visible records, marking the events as experimental in generated metadata.
- `Deprecated: "1"`: present on the `UNC_C_*` and `UNC_H_*` legacy aliases in this chunk.
- `BriefDescription` and, for non-deprecated/newer CHA records, many `PublicDescription` strings.

Major complete or mostly complete event families visible here:

- `UNC_CHA_TxR_VERT_*`: CHA Common Mesh Stop vertical egress events for inserts, nacks, occupancy, starvation, and cycles-not-empty, split by AD/AK/BL rings and agent 0/1 plus IV.
- `UNC_CHA_UPI_CREDITS_ACQUIRED` and `UNC_CHA_UPI_CREDIT_OCCUPANCY`: UPI virtual-network credit acquisition and occupancy for AD request/response, BL NCB/NCS/RSP/WB, VN0, and VNA groups.
- `UNC_CHA_VERT_RING_*_IN_USE`: vertical ring AD/AK/BL/IV in-use events split by up/down and even/odd where applicable.
- `UNC_CHA_WB_PUSH_MTOI`, `UNC_CHA_WRITE_NO_CREDITS`, and `UNC_CHA_XSNP_RESP`: writeback, write-credit stall, and cross-snoop response events.
- `UNC_C_*`: deprecated compact legacy aliases for clock, LLC lookup/victims, TOR inserts/occupancy, and ring/source-throttle style events.
- `UNC_H_*`: deprecated legacy aliases covering transgress credit acquisition/occupancy, core snoop/PMA, directory, egress ordering, HITME, horizontal/vertical ring traffic, IMC reads/writes, IODC, request classes, RxC reject/retry/occupancy, RxR traffic, snoops, TxR horizontal/vertical traffic, no-credit stalls, writebacks, write/read no-credit events, and XSNP responses.

The range contains many repeated event families where the same `EventCode` is reused with different `UMask` values to select sub-events. Examples include `UNC_CHA_XSNP_RESP` and deprecated `UNC_H_XSNP_RESP` using `EventCode: "0x32"` with masks for requester class and response type, and TxR/RxC families using adjacent event codes to distinguish inserts, occupancy, nacks/rejects, cycles-full, cycles-not-empty, and starvation.

## Control Flow

There is no runtime control flow inside this JSON chunk. The only sequencing is table order inside the `uncore-cache.json` array.

The indirect build/runtime flow is:

1. `tools/perf/pmu-events/jevents.py` traverses architecture JSON files under `tools/perf/pmu-events/arch`.
2. Each event object is parsed into a generated `pmu_event` table entry. `EventCode` initializes `event=...`; nonzero `UMask` appends `umask=...`; `Unit` selects the PMU string; descriptions and flags are copied into generated compact string data.
3. The generated `pmu-events.c` is compiled into perf.
4. At runtime, perf matches the CPU to its events table, builds aliases, and allows users to refer to these events by symbolic name instead of raw event selector/mask values.
5. `perf list` and related code expose descriptions, deprecated status, and event encodings from the generated tables.

The deprecated aliases in this chunk do not redirect at runtime by themselves; their descriptions document the replacement event names. The alias entries still carry their own `EventCode`/`UMask` values.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. Its state effect is through generated perf metadata.

At runtime, using one of these aliases programs CHA uncore PMU counters with the encoded event selector and mask. The measured hardware state includes:

- CMS/transgress egress queue allocation, occupancy, nack, starvation, full, and non-empty behavior.
- UPI credit availability and virtual-network credit occupancy.
- Horizontal and vertical mesh/ring utilization for AD, AK, BL, and IV traffic.
- CHA request, response, snoop, HITME, directory, IODC, TOR, LLC, snoop filter, IMC read/write, and cross-snoop response activity.
- No-credit stalls toward memory controller/EDC/SMI destinations and transgress credit classes.

Because all visible records use `Unit: "CHA"` and `PerPkg: "1"`, consumers should treat these as uncore/package-level CHA events rather than core PMU events.

## Dependencies

- `sources/linux/tools/perf/pmu-events/README` documents the PMU JSON-to-generated-C pipeline and runtime alias lookup model.
- `sources/linux/tools/perf/pmu-events/jevents.py` is the primary generator that consumes `EventName`, `BriefDescription`, `PublicDescription`, `Unit`, `PerPkg`, `Deprecated`, `EventCode`, and `UMask`.
- `sources/linux/tools/perf/pmu-events/pmu-events.h` defines the generated table interfaces used by perf.
- `sources/linux/tools/perf/builtin-list.c` prints event names, deprecated flags, and descriptions from generated metadata.
- `sources/linux/tools/perf/tests/pmu-events.c` validates generated PMU event tables for test data and documents comparison expectations such as missing `PublicDescription` leading to no `long_desc`.
- Adjacent chunks of the same JSON file are required for the partial first and last records and for file-level array syntax.

## Risks And Invariants

- Event aliases are user-facing API. Renaming `EventName` values can break scripts that call `perf stat -e <alias>` or parse `perf list`.
- `EventCode` and `UMask` are hardware contracts. A small numeric edit can silently count a different uncore condition while still producing valid JSON and valid generated C.
- Deprecated records still matter for compatibility. Removing or changing `UNC_C_*` or `UNC_H_*` aliases can break legacy workflows even when replacement `UNC_CHA_*` events exist.
- Replacement references in `BriefDescription` are plain text. There is no schema-level guarantee that the named `UNC_CHA_*` replacement exists or has identical semantics.
- Repeated indexed families are easy to corrupt with copy/paste mistakes: agent 0/1, transgress 0-5, left/right, up/down, even/odd, local/remote, core/evict/ext/any, and response-type suffixes often differ only by a suffix and mask.
- Most event objects share `Counter: "0,1,2,3"`, `PerPkg: "1"`, `Experimental: "1"`, and `Unit: "CHA"`. Bulk edits to those fields would affect a large surface of uncore events.
- Chunk-local parsing is unsafe because the requested range starts and ends inside objects. Any validation or summarization must either use the whole JSON file or account for boundary fragments.
- The legacy `UNC_C_*` and `UNC_H_*` sections intentionally duplicate or alias newer `UNC_CHA_*` semantics with different names; deduplication by raw event code/mask alone could remove compatibility aliases.

## Unresolved Cross-Chunk References

- The first overlapped object begins at line 5906 before this chunk. Lines 5914-5916 only show `UMask: "0x4"` and `Unit: "CHA"` for `UNC_CHA_TxR_VERT_CYCLES_NE.BL_AG0`; its name, event code, descriptions, and flags are in the previous chunk.
- Earlier `UNC_CHA_TxR_VERT_CYCLES_NE` members such as AD and AK variants are outside this chunk, so the family is incomplete at the start.
- The final overlapped object begins at line 12890 and continues past line 12894. This chunk sees the description, counter, deprecated flag, and `EventCode` for `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE`, but its `EventName`, `UMask`, unit, and closing syntax are in the next chunk.
- The remaining deprecated `UNC_H_XSNP_RESP` tail, including `EXT_RSPS_FWDM` and `EXT_RSP_HITFSE`, is outside the requested range.
- The authoritative hardware meaning of CHA ring names, response classes, and mask bit combinations is external to this JSON; this chunk supplies perf metadata, not the silicon specification.


### chunk_c2d43d3eb2a5_0003 lines 12895-12923

# Chunk Research: chunk_c2d43d3eb2a5_0003

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-cache.json`
Line range: 12895-12923

## Scope

This chunk is the final slice of the SkylakeX `uncore-cache.json` PMU event table. It contains the tail of one JSON event object, two complete JSON event objects, and the closing `]` for the top-level array.

All visible event records are deprecated aliases in the `UNC_H_XSNP_RESP.*` namespace for CHA XSNP response events:

- `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE`, visible only from `EventName` through `Unit` in this line range.
- `UNC_H_XSNP_RESP.EXT_RSPS_FWDM`, fully visible.
- `UNC_H_XSNP_RESP.EXT_RSP_HITFSE`, fully visible and immediately followed by the array terminator.

## APIs And Data Defined

The chunk contributes declarative perf PMU event metadata, not C APIs. Each object supplies fields consumed by perf's PMU event tooling and runtime lookup path:

- `EventName` is the user-facing event selector name accepted through perf event aliases.
- `EventCode` and `UMask` encode the raw event selector bits for the PMU event.
- `Counter` limits these events to CHA counters `0,1,2,3`.
- `Unit` is `CHA`, so these aliases belong to the uncore Caching/Home Agent PMU unit.
- `PerPkg` is `1`, indicating package-level event aggregation semantics in this metadata.
- `Experimental` is `1`, marking the events as experimental in the event table.
- `Deprecated` is `1` on the two complete records in this range, and the first partial record visibly belongs to the same deprecated alias sequence.
- `BriefDescription` on the two complete records points users to the replacement names `UNC_CHA_XSNP_RESP.EXT_RSPS_FWDM` and `UNC_CHA_XSNP_RESP.EXT_RSP_HITFSE`.

The visible encodings are:

- `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE`: `UMask` `0x22`, `Unit` `CHA`; its `EventCode`, `Counter`, and deprecation text are before the requested range.
- `UNC_H_XSNP_RESP.EXT_RSPS_FWDM`: `EventCode` `0x32`, `UMask` `0x28`, `Counter` `0,1,2,3`.
- `UNC_H_XSNP_RESP.EXT_RSP_HITFSE`: `EventCode` `0x32`, `UMask` `0x21`, `Counter` `0,1,2,3`.

## Control Flow

There is no executable control flow in this chunk. It is static JSON data.

The only structural flow is JSON parsing order:

1. Finish the already-open `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE` object.
2. Parse the complete `UNC_H_XSNP_RESP.EXT_RSPS_FWDM` object.
3. Parse the complete `UNC_H_XSNP_RESP.EXT_RSP_HITFSE` object.
4. Close the top-level event array at line 12923.

Downstream control flow is outside this file: perf's PMU event generator/parser reads the array, validates field names and encodings, and exposes event aliases for user selection.

## State And Data Effects

This chunk has no direct runtime state effects. It does not mutate memory, configure counters, access hardware, allocate resources, or call code.

The data can indirectly affect perf behavior when this JSON is converted into perf event tables:

- Deprecated aliases may still resolve for compatibility with older event names.
- `EventCode` and `UMask` determine the raw bits programmed for the selected CHA uncore counter.
- `Counter` constrains valid hardware counters for these aliases.
- `PerPkg` influences interpretation/reporting for package-scoped uncore events.
- The closing bracket is structurally significant: malformed edits at this tail can invalidate the entire JSON file.

## Dependencies

- The records depend on the surrounding top-level JSON array that starts earlier in `uncore-cache.json`.
- The first visible event is incomplete within this chunk and depends on earlier lines for its `BriefDescription`, `Counter`, `Deprecated`, and `EventCode` fields.
- The replacement event names referenced by the visible descriptions are defined earlier in the same source file as `UNC_CHA_XSNP_RESP.EXT_RSPS_FWDFE`, `UNC_CHA_XSNP_RESP.EXT_RSPS_FWDM`, and `UNC_CHA_XSNP_RESP.EXT_RSP_HITFSE`.
- The file is part of Linux `tools/perf/pmu-events`, whose build and runtime event lookup machinery consumes architecture-specific JSON event files.
- Semantic correctness depends on Intel SkylakeX uncore PMU documentation for CHA XSNP response event encodings; this JSON chunk only records the metadata.

## Risks And Invariants

- Deprecated aliases must continue to point to the intended replacement events. A mismatch between `BriefDescription` and `EventName` would confuse users and compatibility tooling.
- The alias encodings should remain consistent with their replacement `UNC_CHA_XSNP_RESP.*` events. Divergent `EventCode`, `UMask`, `Counter`, or `Unit` values could make the deprecated alias measure a different hardware condition than the new name.
- Because line 12923 closes the file's top-level JSON array, a trailing comma after the final object or a missing bracket would break parsing of the whole SkylakeX uncore-cache event table.
- The chunk ends the oversized file, so later chunks cannot repair malformed JSON structure introduced here.
- The `UNC_H_` prefix is legacy/deprecated while `Unit` remains `CHA`; consumers should treat these as compatibility aliases rather than current canonical event names.
- `Experimental` and `Deprecated` are string values, matching the style of the surrounding perf PMU JSON data. Converting them to booleans could violate local schema expectations.

## Unresolved Cross-Chunk References

- Lines before 12895 contain the beginning of the `UNC_H_XSNP_RESP.EXT_RSPS_FWDFE` object, including its description, counter list, deprecation marker, and event code.
- Earlier chunks contain the canonical `UNC_CHA_XSNP_RESP.EXT_RSPS_FWDFE`, `UNC_CHA_XSNP_RESP.EXT_RSPS_FWDM`, and `UNC_CHA_XSNP_RESP.EXT_RSP_HITFSE` records referenced by these deprecated aliases.
- The broader `UNC_H_XSNP_RESP.*` deprecated alias group begins before this range; this chunk only captures its final entries.
- Perf's JSON schema handling, event-table generation, and uncore PMU programming paths are outside this chunk.

