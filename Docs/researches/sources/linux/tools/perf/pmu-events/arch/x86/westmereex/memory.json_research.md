# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereex/memory.json

## Purpose

This file defines Westmere-EX PMU aliases for memory access behavior, centered on offcore response filtering. It contains 68 records: one misaligned store-reference event and 67 `OFFCORE_RESPONSE.*` aliases that distinguish request type, DRAM locality, LLC miss status, snoop outcomes, and remote-cache ownership states.

## Important APIs/Data Structures

The file is a JSON array of pmu-events records. Core fields are:

- `EventName`: aliases such as `MISALIGN_MEM_REF.STORE`, `OFFCORE_RESPONSE.ANY_DATA.LOCAL_DRAM`, `OFFCORE_RESPONSE.ANY_REQUEST.ANY_LLC_MISS`, and request/outcome combinations for data, instruction fetch, read-for-ownership, and other request classes.
- `EventCode` and `UMask`: base PMU selector fields. Most offcore records use event code `0xB7` and mask `0x1`.
- `Counter`: offcore response records are restricted to counter `2`, while the misaligned store event can use `0,1,2,3`.
- `MSRIndex` and `MSRValue`: offcore filter programming, with records using MSR index `0x1A6` and selector values such as `0x6011`, `0xF811`, `0x4011`, and `0x2011`.
- `SampleAfterValue` and `BriefDescription`: sampling hints and user-facing descriptions.

## Control Flow

There is no executable control flow. The logical data flow is a matrix over offcore request classes and response classes. Perf's generator reads each row and emits event metadata that later causes perf to program both the event selector and the offcore-response MSR selector.

## Dependencies

The offcore records depend on Westmere-EX's model-specific offcore response MSR layout. The `Counter` restriction depends on hardware support for offcore response events on counter `2`. The file also depends on the shared perf pmu-events schema accepting `MSRIndex` and `MSRValue`.

## Integration Points

This file integrates with the generated Westmere-EX perf event map and overlaps conceptually with `cache.json`, which also includes many offcore and cache hierarchy aliases. It provides memory-system diagnostic aliases for perf users investigating NUMA locality, LLC misses, remote cache hits, and DRAM sourcing.

## Risks

The highest risk is incorrect `MSRValue` encoding. The base event code is reused heavily, so the MSR selector is what differentiates most aliases. Any mistake can silently count the wrong offcore response class. Another risk is duplication or semantic overlap with `cache.json`; alias names must remain unique across the model's generated event namespace.

## Test/Build Signals

Signals include valid JSON, successful pmu-events generation, and checks that offcore response aliases include both `MSRIndex` and `MSRValue`. Representative runtime validation would resolve an alias such as `OFFCORE_RESPONSE.ANY_DATA.LOCAL_DRAM` and confirm perf programs event `0xB7`, mask `0x1`, counter `2`, and the expected offcore MSR selector.
