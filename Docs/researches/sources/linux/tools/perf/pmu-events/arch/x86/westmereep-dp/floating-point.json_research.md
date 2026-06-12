# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-dp/floating-point.json

## Purpose

This file defines 28 Westmere-EP DP floating-point and SIMD PMU events for perf. The events cover x87 assists, computational FP operation classes, FP/MMX transition penalties, and 64-bit/128-bit SIMD integer operation categories. It is a data table, not executable code.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`; `PEBS` appears on the `FP_ASSIST.*` precise events. Event families include `FP_ASSIST`, `FP_COMP_OPS_EXE`, `FP_MMX_TRANS`, `SIMD_INT_128`, and `SIMD_INT_64`.

## Control Flow

There is no local control flow. Consumers iterate the array, register each event name with its event select and umask values, and apply the optional `PEBS` marker when precise sampling is requested. The file's ordering groups events by hardware family.

## Dependencies

The entries depend on Westmere-EP DP core PMU encoding semantics. All listed events use generic counters `0,1,2,3`; `FP_ASSIST.*` depends on PEBS support and lower default sample period `20000`, while operation-counting events generally use `200000` or `2000000`.

## Integration Points

Perf's PMU event table generation and event lookup can expose these names to commands such as `perf list` and translate selected names into raw event encodings. The file integrates with the surrounding Westmere-EP DP event directory by supplying only the floating-point category.

## Risks

The file has several closely related masks under shared event codes (`0x10`, `0x12`, and `0xFD`), so a wrong `UMask` would silently count a different SIMD or FP class. The `FP_ASSIST.*` entries are marked precise; if a consumer ignores `PEBS`, sampling behavior may differ from the event description.

## Test/Build Signals

Useful validation signals are JSON parse success, stable event count of 28, and presence of required fields on every entry. Build-time event-table generation should preserve names such as `FP_ASSIST.ALL` and `SIMD_INT_128.PACKED_ARITH`, and runtime perf listing should show these events under the Westmere-EP DP model.
