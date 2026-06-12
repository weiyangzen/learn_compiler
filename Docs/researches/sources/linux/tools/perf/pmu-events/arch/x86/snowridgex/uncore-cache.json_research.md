# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-cache.json

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8eed68082879_0001: lines 1-5273
- chunk_96c6f7d1b98e_0002: lines 5274-8543

## Synthesized Findings

### chunk_8eed68082879_0001 lines 1-5273

# Chunk Research: chunk_8eed68082879_0001

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-cache.json`
Line range: 1-5273

## Scope

This chunk is the opening portion of the Snow Ridge X uncore cache PMU event table used by Linux perf. It starts the top-level JSON array and contains CHA, or Caching/Home Agent, uncore events for Snow Ridge X through the beginning of the `UNC_CHA_TOR_INSERTS.IA_MISS_CRD_PREF` object. The requested line range is not a complete JSON document: line 5273 falls inside that object, whose remaining fields and closing brace continue after this chunk.

The visible data is declarative, not executable code. It defines perf event metadata consumed by `tools/perf/pmu-events/jevents.py` to generate compact C event tables for perf. All complete event objects in this range have `Unit: "CHA"` and `PerPkg: "1"`, so `jevents.py` maps them to the uncore CHA PMU name rather than to a core PMU.

## APIs And Data Defined

- The public data API is a JSON array of event dictionaries. Each dictionary describes one perf-visible event or subevent using keys such as `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, `PublicDescription`, `Experimental`, and `Deprecated`.
- There are 489 complete event objects wholly inside lines 1-5273. A 490th object starts at line 5267 but is incomplete within the requested range.
- The first complete event is `UNC_CHA_AG0_AD_CRD_ACQUIRED0.TGR0`; the last complete event is `UNC_CHA_TOR_INSERTS.IA_MISS_CRD`.
- All complete objects have `BriefDescription`, `Counter`, `EventName`, `PerPkg`, and `Unit`.
- `EventCode` appears on 488 complete objects. `UNC_CHA_CLOCKTICKS` omits `EventCode`, so `jevents.py` will default its event code contribution to zero.
- `UMask` appears on 442 complete objects. Missing `UMask` is used for events whose selector is fully implied by the event code or by additional hardware filtering, such as clockticks, some LLC lookup filters, some pipe reject selectors, high-numbered memory-controller read-credit selectors, and some TOR insert aliases.
- `PublicDescription` appears on 441 complete objects. Several terse or deprecated aliases rely only on `BriefDescription`.
- `Experimental: "1"` appears on 464 complete objects. The 25 complete objects without that marker include stable or less experimental-looking entries such as `UNC_CHA_CLOCKTICKS`, `UNC_CHA_CMS_CLOCKTICKS`, selected IMC read/write counts, `UNC_CHA_REQUESTS.READS`, `UNC_CHA_REQUESTS.WRITES`, several SF eviction states, and many TOR insert IA hit/miss selectors.
- `Deprecated: "1"` appears on seven complete objects: six `UNC_CHA_LLC_LOOKUP.*` legacy aliases and `UNC_CHA_TOR_INSERTS.DDR4`, which points users to `UNC_CHA_TOR_INSERTS.DDR`.
- Most complete events are usable on counters `0,1,2,3`; the visible exception is `UNC_CHA_RxC_OCCUPANCY.IRQ`, which lists `Counter: "0"`.

Major visible event families include:

- Agent credit events for CMS Agent 0 and Agent 1: AD/BL credit acquired and occupancy families, split between low transgress selectors `TGR0` through `TGR7` and high selectors `TGR8` through `TGR10`.
- Baseline clocks and occupancy: `UNC_CHA_CLOCKTICKS`, `UNC_CHA_CMS_CLOCKTICKS`, and `UNC_CHA_COUNTER0_OCCUPANCY`.
- Coherency and request events: `UNC_CHA_CORE_SNP`, `UNC_CHA_DIRECT_GO`, `UNC_CHA_DIRECT_GO_OPC`, `UNC_CHA_REQUESTS`, `UNC_CHA_SF_EVICTION`, `UNC_CHA_SNOOPS_SENT`, `UNC_CHA_SNOOP_RESP_LOCAL`, and `UNC_CHA_SNOOP_RSP_MISC`.
- LLC and TOR events: `UNC_CHA_LLC_LOOKUP`, `UNC_CHA_LLC_VICTIMS`, and the start of `UNC_CHA_TOR_INSERTS`.
- Mesh and ring pressure events: horizontal ring in-use counters, ring bounces, ring sink starvation, ring source throttling, RxC insert/reject/retry/occupancy families, RxR bypass/starvation/insert/occupancy families, and stall-on-no-transgress-credit families.
- Memory-controller interaction events: `UNC_CHA_BYPASS_CHA_IMC`, `UNC_CHA_IMC_READS_COUNT`, `UNC_CHA_IMC_WRITES_COUNT`, and `UNC_CHA_READ_NO_CREDITS`.
- Pipeline and distress events: `UNC_CHA_PIPE_REJECT`, `UNC_CHA_DISTRESS_ASSERTED`, `UNC_CHA_EGRESS_ORDERING`, `UNC_CHA_MISC`, and `UNC_CHA_MISC_EXTERNAL`.

## Control Flow

This chunk has no runtime branches or direct control flow. Its effective control flow is build-time and lookup-time:

1. `jevents.py` loads the JSON file as part of the x86 Snow Ridge X PMU event corpus.
2. For each event dictionary, it canonicalizes selected fields, lowercases `EventName` for internal storage, maps `Unit: "CHA"` to the perf PMU name for CHA uncore events, and records descriptions, deprecation, package scope, and selector data.
3. `EventCode`, `UMask`, and related optional fields are emitted into generated C data that perf later searches when users run commands such as `perf list` or request a named event.
4. At runtime, perf resolves event names back to PMU type and config fields, then opens the matching uncore PMU events through the kernel perf_event interface.

Because this file is declarative, wrong data does not alter Python or C control flow directly. Instead, it changes which hardware event perf programs, whether an event appears in listings, and whether metrics or user commands can resolve a named event.

## State And Data Effects

- The chunk defines immutable source data for generated perf PMU event tables.
- `EventName` is the stable user-facing selector name and is also referenced by metrics code and generated event tables. Names in this chunk are mostly `UNC_CHA_*` with suffixes for subevent selectors such as `.TGR0`, `.AD`, `.IA_MISS`, or `.BL_CRD`.
- `EventCode` and `UMask` are the core hardware-selector state. Repeated `EventCode` values with different `UMask` values intentionally form subevents under one hardware event family.
- `Counter` constrains counter placement. Nearly all visible events can use CHA counters 0-3, while the single-counter occupancy case documents a real hardware limitation.
- `PerPkg: "1"` marks package-level uncore accounting. Consumers and metric expressions must aggregate across packages and CHA instances carefully.
- `Experimental` and `Deprecated` influence presentation and filtering in perf's generated metadata; they are semantic flags, not hardware selector bits.
- Missing fields are meaningful. A missing `PublicDescription` reduces help text, a missing `UMask` can indicate an event-code-only selector or a filter-only alias, and a missing `EventCode` defaults to zero in `jevents.py`.

## Dependencies

- Build-time consumer: `sources/linux/tools/perf/pmu-events/jevents.py` parses these JSON dictionaries and emits generated C event tables.
- Runtime users: perf commands consume the generated tables through `pmu-events` support and match names such as `UNC_CHA_TOR_INSERTS.IA_MISS`.
- Metrics dependencies: `sources/linux/tools/perf/pmu-events/intel_metrics.py` and architecture metric JSON files reference several CHA names also visible here, including `UNC_CHA_CLOCKTICKS`, `UNC_CHA_REQUESTS.*`, and `UNC_CHA_TOR_INSERTS.*`.
- Hardware dependency: the data is specific to Snow Ridge X uncore CHA PMUs. Correctness depends on Intel's event encodings for this platform, including CHA unit naming, event codes, umasks, counter restrictions, package scope, and deprecation mappings.
- Neighbor files in `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/` provide the rest of the platform PMU catalog, including core, memory, I/O, interconnect, power, and other uncore event groups.

## Risks And Invariants

- The line range is not JSON-complete. Any chunk-local parser must either stop at the last complete object on line 5266 or merge with the next chunk before validating the full file.
- Event names are API surface. Renaming a visible `UNC_CHA_*` event can break user command lines, generated metric expressions, and compatibility with documentation.
- Event-code and umask combinations must remain exact. Many families intentionally reuse one `EventCode` with different `UMask` values; treating duplicate event codes as conflicts would be wrong.
- Missing `UMask` is not automatically invalid. Several visible events omit it by design, so validation should distinguish schema permissiveness from actual missing selector data.
- Missing `EventCode` on `UNC_CHA_CLOCKTICKS` relies on `jevents.py` defaulting absent event codes to zero. A stricter schema or generator change could alter how that event is emitted.
- Deprecated entries must remain visible enough to guide users. Removing them without preserving aliases or replacement descriptions would reduce compatibility.
- Counter restrictions are part of the hardware contract. Changing `UNC_CHA_RxC_OCCUPANCY.IRQ` from counter 0 only to counters 0-3 would make perf accept placements the hardware may not support.
- `PerPkg: "1"` matters for aggregation. Metrics using `source_count`, package count, or CHA instance count can be skewed if package-scoped uncore events are converted to core-like events.
- Some descriptions contain typos or terse wording inherited from source data. Cleaning text can accidentally change documented meanings, especially where similar event families differ only by AD/AK/AKC/BL/IV, credited/uncredited, hit/miss, or local/remote qualifiers.

## Unresolved Cross-Chunk References

- The object beginning at line 5267 for `UNC_CHA_TOR_INSERTS.IA_MISS_CRD_PREF` continues beyond line 5273; its remaining fields, closing brace, and comma are outside this chunk.
- The rest of `UNC_CHA_TOR_INSERTS` after `IA_MISS_CRD` is outside this chunk, including additional IA miss selectors and later TOR insert subevents.
- The full file continues through line 8543, so this report cannot verify the closing top-level array or later event families.
- Full generated output cannot be checked from this chunk alone because `jevents.py` processes whole JSON files and platform directories.
- Hardware meaning for selector encodings such as high-bit `UMask` values in `UNC_CHA_LLC_LOOKUP.*` and `UNC_CHA_TOR_INSERTS.*` depends on external Snow Ridge X PMU documentation and later consumer logic not present in this JSON slice.


### chunk_96c6f7d1b98e_0002 lines 5274-8543

# Chunk Research: chunk_96c6f7d1b98e_0002

Source path: `sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-cache.json`
Line range: 5274-8543

## Scope

This chunk is the final portion of the Snow Ridge X uncore cache PMU event JSON file. It is not executable code; it is a JSON event catalog consumed by Linux perf's PMU event tooling to expose named uncore CHA events and their raw encodings.

The range starts in the middle of an existing event object: lines 5274-5275 only show the trailing `UMask` and `Unit` for the previous `UNC_CHA_TOR_INSERTS.IA_MISS_CRD_PREF` object whose `EventName` and descriptions are above this chunk. The first complete event in this chunk is `UNC_CHA_TOR_INSERTS.IA_MISS_DRDPTE` at lines 5278-5286. The file ends in this chunk with `UNC_CHA_XPT_PREF.SENT1` and the closing JSON array bracket at line 8543.

## APIs And Exported Surface

The exported surface is the set of perf event aliases defined by `EventName`. Each JSON object maps a public named event to PMU encoding fields and descriptive metadata. There are no functions, structs, classes, local variables, callbacks, or runtime APIs in this chunk.

Common fields visible in this chunk:

- `EventName`: the perf-visible alias, all under the `UNC_CHA_*` namespace.
- `EventCode`: the raw CHA uncore event selector.
- `UMask`: the raw unit-mask / extended selector when present.
- `Counter`: almost always `0,1,2,3`, indicating valid CHA counters.
- `Unit`: always `CHA`, binding these aliases to the CHA uncore PMU.
- `PerPkg`: usually `1`, marking package-scoped aggregation semantics.
- `Experimental`: present on many lower-level or less user-stable events.
- `BriefDescription` and `PublicDescription`: user-facing descriptions surfaced by perf tooling and documentation generation.

Major event families in the chunk:

- `UNC_CHA_TOR_INSERTS.*` at lines 5278-5825: TOR insertion counts, continuing the family from the previous chunk. This range covers IA miss variants, IA RFO/writeback/write-combining variants, IO hit/miss/opcode variants, interrupt/PRQ filters, locality filters, memory-type filters, and opcode match filters.
- `UNC_CHA_TOR_OCCUPANCY.*` at lines 5828-6582: TOR occupancy events with largely parallel qualifiers to `TOR_INSERTS`, including IA/IO hit and miss forms, opcode classes, locality filters, memory-type filters, and PRQ filters.
- `UNC_CHA_TxR_HORZ_*` at lines 6584-7319: horizontal CMS/ring transmit-resource events for address/data (`AD`), data (`BL`), acknowledgment (`AK`/`AKC`), invalidation (`IV`), credited and uncredited traffic, bypass, full/not-empty cycles, inserts, NACKs, occupancy, and injection starvation.
- `UNC_CHA_TxR_VERT_*` at lines 7321-8063: vertical CMS/ring resource events, split by agent 0/1 and by subchannels such as `AD`, `AK`, `AKC`, `BL`, `IV`, and `TGC`. These include address/data slots used, bypass, full/not-empty cycles, inserts, NACKs, occupancy, and starvation.
- `UNC_CHA_VERT_RING_*_IN_USE.*` at lines 8066-8305: vertical ring usage cycle events for `AD`, `AKC`, `AK`, `BL`, `IV`, and `TGC`, with up/down and even/odd qualifiers where applicable.
- `UNC_CHA_WB_PUSH_MTOI.*` at lines 8308-8327: writeback push destination events for LLC versus memory.
- `UNC_CHA_WRITE_NO_CREDITS.MC*` at lines 8330-8475: iMC write-credit-empty events for memory-controller filters `MC0` through `MC13`.
- `UNC_CHA_XPT_PREF.*` at lines 8478-8541: XPT prefetch sent/drop events, split by path/index 0/1 and by no-credit or conflict drop reason.

## Control Flow

There is no runtime control flow in this chunk. Its effective "flow" is data-driven:

1. Perf's event-generation tools parse the JSON array.
2. Each event object becomes a named PMU event entry for Snow Ridge X.
3. At runtime, perf resolves a user-facing `EventName` alias to an `EventCode`, optional `UMask`, and target PMU `Unit`.
4. The kernel/perf PMU programming path uses those encodings to configure CHA counters.

Within the file, ordering is mostly by event family and hardware event code. `TOR_INSERTS` uses event code `0x35`; `TOR_OCCUPANCY` uses `0x36`; horizontal transmit-resource families use `0xA0` through `0xA7`; vertical transmit-resource families use `0x90` through `0x9E`; vertical ring-in-use families use `0xB0` through `0xB5`; `WB_PUSH_MTOI` uses `0x56`; `WRITE_NO_CREDITS` uses `0x5A`; and `XPT_PREF` uses `0x6f`.

## State And Data Model

This chunk defines no mutable software state. It models hardware-observable CHA state as counter event aliases.

The TOR entries count either successful TOR inserts or TOR occupancy for qualified transaction classes. Qualifiers include requester domain (`IA`, `IO`, IRQ, PRQ), cache outcome (`HIT`, `MISS`), operation type (`CRD`, `DRDPTE`, `DRD_OPT`, `RFO`, `WCIL`, `WIL`, `ITOM`, `PCIRDCUR`, writebacks), locality (`LOC_*`, `LOCAL_TGT`), memory target (`DDR`, `NEARMEM`, `NOT_NEARMEM`), and special opcode matching (`MATCH_OPC`, `PREMORPH_OPC`).

The transmit-resource sections model ring/CMS pipeline state. Horizontal events use shared channel classes such as `AD_ALL`, `AD_CRD`, `AD_UNCRD`, `BL_ALL`, `BL_CRD`, `BL_UNCRD`, `AK`, `AKC_UNCRD`, and `IV`. Vertical events use agent-qualified channel names such as `AD_AG0`, `AD_AG1`, `AK_AG0`, `AK_AG1`, `BL_AG0`, `BL_AG1`, `IV_AG0`, `IV_AG1`, and `AKC_AG0/1`.

The vertical ring-in-use events count cycles where ring traffic is present at a ring stop. Their descriptions encode topology assumptions: two rings for most directions, side-dependent interpretation of up/down, first-half versus second-half CBo placement, and even/odd ring monitoring. `IV` is described as a single ring, so its event names expose only `UP` and `DN`.

The memory-controller credit events expose per-controller filters. `MC0` through `MC7` have explicit power-of-two `UMask` values from `0x1` through `0x80`; `MC8` through `MC13` appear without visible `UMask` fields in this chunk, which may rely on generated defaults, schema-specific interpretation, or may need validation against the upstream source/generator.

## Dependencies

- The file depends on perf's PMU event JSON schema and parser/generator. Field names such as `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, `PerPkg`, `Experimental`, and description fields must remain compatible with perf tooling.
- Semantics depend on the Snow Ridge X uncore CHA hardware event specification. The JSON itself does not define what individual raw `UMask` bitfields mean beyond the descriptions.
- Runtime use depends on the Linux perf uncore PMU support for CHA units and on the platform exposing the matching PMUs.
- Several descriptions use architecture-specific terms that are not defined in this chunk, including TOR, CHA/CBo, LLC, SF, CMS, AD/AK/AKC/BL/IV/TGC rings, PRQ, IOSF, XPT, iMC, and near-memory filters.
- The chunk is part of one larger JSON array. Validity depends on the preceding objects and the closing array syntax matching the rest of the file.

## Risks And Failure Modes

- The chunk starts mid-object. A per-chunk parser that expects line 5274 to begin a complete JSON object will misinterpret the first two lines; the complete `IA_MISS_CRD_PREF` event must be recovered from the previous chunk.
- Event metadata is raw-hardware sensitive. A wrong `EventCode`, `UMask`, `Unit`, or `Counter` silently points perf users at the wrong counter behavior.
- Some aliases intentionally share or closely mirror encodings. For example, `IA_MISS_FULL_STREAMING_WR` and `IA_MISS_WCILF` both use the same visible `UMask` pattern, and `IA_MISS_PARTIAL_STREAMING_WR` mirrors `IA_MISS_WCIL`; the occupancy family repeats the same alias pattern. Merged documentation should treat these as aliases/semantic synonyms unless the hardware spec says otherwise.
- Several filter-style events in the TOR families appear without a visible `UMask`, including `ISOC`, `LOCAL_TGT`, `MATCH_OPC`, `MISS`, `MMCFG`, `NEARMEM`, `NONCOH`, `NOT_NEARMEM`, and `PREMORPH_OPC` in `TOR_INSERTS`, plus comparable `TOR_OCCUPANCY` filters. These may be valid schema entries, but they are high-value validation targets because missing `UMask` can produce unusable or over-broad aliases.
- `UNC_CHA_WRITE_NO_CREDITS.MC8` through `.MC13` also lack visible `UMask` values, unlike `.MC0` through `.MC7`. This asymmetry should be checked against the source data or generator expectations.
- Many entries are marked `Experimental`. Tooling and user documentation should avoid assuming long-term stable semantics for those aliases.
- Descriptions contain duplicated wording, inconsistent capitalization, and suspicious text fragments such as `Dropped (on 0?)`, `Dropped (on 1?)`, and a `TGC` starvation entry whose brief description says `AKC - Agent 0`. These are documentation-quality risks and may indicate generated-source quirks.
- The file terminates in this chunk. Any later appended events must preserve valid JSON array structure and the final closing bracket.

## Unresolved Cross-Chunk References

- The preceding chunk is required to reconstruct the full event object that ends at lines 5274-5275 and to understand the earlier `TOR_INSERTS.IA_MISS_*` sequence.
- Earlier lines contain the start of the JSON array, file-level context, and all event families before the middle of `TOR_INSERTS`.
- Hardware definitions for raw `UMask` bit fields, extended opcode matching, ring topology, and memory-controller mapping are outside this file.
- Perf generator scripts and downstream generated C tables are outside this chunk, so this analysis cannot confirm exactly how entries without `UMask` are encoded after generation.
- Platform/kernel support for Snow Ridge X CHA PMUs is outside this JSON catalog and must be checked elsewhere when validating whether these aliases are actually usable at runtime.

