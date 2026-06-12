# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-cxl.json

## Purpose

This JSON file supplies Sapphire Rapids perf event aliases for the uncore CXL blocks. It defines 56 package-scoped events covering CXL clock ticks, receive and transmit flit classes, packing-buffer inserts/full/not-empty states, arbitration/grant FIFO style insert counts, and selected link or protocol status events such as CRC errors, init, LLCRD, and retry flits.

The catalog is split across `CXLCM` and `CXLDP` units. `CXLCM` accounts for 49 entries and covers the cache/memory CXL management-side traffic. `CXLDP` accounts for 7 entries and covers clock ticks plus transmit allocation groups for M2S and U2C traffic.

## Important APIs/Data Structures

The file is a top-level JSON array of perf PMU event objects. Each object uses the perf event-table schema with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, `Unit`, and `PerPkg`. Most entries also carry `Experimental: "1"`; only the two clocktick events omit that marker.

Important event families include:

- `UNC_CXLCM_CLOCKTICKS` and `UNC_CXLDP_CLOCKTICKS` using `EventCode: "0x01"` for low-frequency or unit clock tick counting.
- `UNC_CXLCM_RxC_AGF_INSERTS.*` using `EventCode: "0x43"` for receive-side cache and memory allocation inserts.
- `UNC_CXLCM_RxC_FLITS.*` using `EventCode: "0x4b"` for receive-side flit categories such as valid, protocol, control, headerless, AK, BE, SZ, and valid-message counts.
- `UNC_CXLCM_RxC_MISC.*` using `EventCode: "0x40"` for CRC errors and link/control flits.
- `UNC_CXLCM_RxC_PACK_BUF_FULL.*`, `UNC_CXLCM_RxC_PACK_BUF_INSERTS.*`, and `UNC_CXLCM_RxC_PACK_BUF_NE.*` using `EventCode` values `0x52`, `0x41`, and `0x42`.
- `UNC_CXLCM_TxC_FLITS.*` and `UNC_CXLCM_TxC_PACK_BUF_INSERTS.*` using `EventCode` values `0x05` and `0x02`.
- `UNC_CXLDP_TxC_AGF_INSERTS.*` using `EventCode: "0x02"` for M2S and U2C data, request, and response allocation groups.

Counter eligibility is encoded directly in `Counter`. The `CXLCM` clocktick event can use counters `0,1,2,3,4,5,6,7`; 14 `CXLCM` events can use `0,1,2,3`; 34 `CXLCM` events can use `4,5,6,7`; all 7 `CXLDP` events can use `0,1,2,3`.

## Control Flow

The file is declarative and has no executable control flow. During perf PMU event-table generation and lookup, each JSON object becomes an alias that maps a human-readable `EventName` to PMU programming fields: unit, event code, unit mask, allowed counters, package scope, and experimental status.

The logical flow for users is alias selection by name, followed by perf resolving the selected alias into the uncore CXL PMU selector fields. Event-name suffixes encode the measurement dimension: traffic direction (`RxC` or `TxC`), buffer or flit family, and protocol/data class such as `CACHE_REQ`, `CACHE_RSP`, `CACHE_DATA`, `MEM_REQ`, `MEM_DATA`, `M2S_*`, or `U2C_*`.

## Dependencies

The table depends on Sapphire Rapids systems exposing CXL uncore PMUs that correspond to `CXLCM` and `CXLDP`. It also depends on perf's common PMU event JSON machinery recognizing the standard fields used here, including string-valued hexadecimal `EventCode` and `UMask`, comma-separated `Counter` lists, `PerPkg`, and `Experimental`.

The event semantics depend on the hardware-defined CXL uncore event encodings. The JSON does not define derived metrics, formulas, or cross-event constraints; it assumes the perf PMU backend and hardware documentation give meaning to the event codes and masks.

## Integration Points

This file integrates into the Sapphire Rapids x86 PMU event catalog under `tools/perf/pmu-events`. Once generated into perf's event tables, the aliases should appear in `perf list` on matching systems and can be used by `perf stat` or other perf tooling to count CXL uncore activity.

The events are useful alongside Sapphire Rapids core, memory-controller, UPI, IIO, and other uncore event files when analyzing CXL-attached memory or device behavior. Receive-side `CXLCM` events show CXL traffic arriving into the cache/memory management path, transmit-side events show packed outgoing traffic, and `CXLDP` events expose data-path allocation behavior for M2S and U2C classes.

## Risks

Fifty-four of the 56 entries are marked experimental, so downstream tools and users should treat most non-clocktick names and descriptions as subject to validation or future correction. Several descriptions appear easy to confuse with their event names, for example cache request/response/data and memory request/data variants with similar text; consumers should rely on the full `EventName`, `EventCode`, and `UMask`, not description text alone.

The counter lists are not uniform across event families. Tooling that ignores `Counter` can try to schedule events on invalid counters, especially because some `CXLCM` events are limited to counters `0-3` while others are limited to `4-7`. The shared `EventCode: "0x02"` across `CXLCM_TxC_PACK_BUF_INSERTS.*` and `CXLDP_TxC_AGF_INSERTS.*` is safe only when `Unit` is preserved as part of the selector context.

## Test/Build Signals

The file parses as valid JSON and contains 56 event objects. Field-level checks should confirm that every entry has `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, `Unit`, and `PerPkg`, and that unit values remain limited to `CXLCM` and `CXLDP`.

Build validation should include the perf PMU event-table generation path for Sapphire Rapids. Runtime validation on appropriate hardware should check that `perf list` exposes representative `UNC_CXLCM_*` and `UNC_CXLDP_*` aliases, and that short `perf stat` runs can schedule examples from clockticks, receive flits, transmit flits, packing-buffer, AGF insert, and miscellaneous error/control families without counter-placement failures.
