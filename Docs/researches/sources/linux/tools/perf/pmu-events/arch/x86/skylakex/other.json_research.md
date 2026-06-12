# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/other.json

## Purpose

`other.json` contains a small SkylakeX PMU event catalog for core power-license state, power throttling, hardware interrupts, and memory disambiguation history resets. It covers events that do not fit cleanly into the larger front-end, memory, cache, pipeline, or uncore topic files.

## Important APIs and Data Structures

The file is a JSON array of 6 event objects:

- `CORE_POWER.LVL0_TURBO_LICENSE`, `CORE_POWER.LVL1_TURBO_LICENSE`, and `CORE_POWER.LVL2_TURBO_LICENSE` count core cycles in baseline, AVX2-class, and AVX-512-class turbo license levels.
- `CORE_POWER.THROTTLE` counts core cycles where the out-of-order engine is throttled due to a pending power level request.
- `HW_INTERRUPTS.RECEIVED` counts hardware interrupts received by the processor.
- `MEMORY_DISAMBIGUATION.HISTORY_RESET` records memory-disambiguation history resets.

Each event uses the common event object fields `BriefDescription`, `Counter`, `EventCode`, `EventName`, `SampleAfterValue`, and `UMask`; most include `PublicDescription`. There are no `PEBS`, `MSRIndex`, `MSRValue`, `CounterMask`, errata, or edge/invert modifiers in this file.

## Control Flow

The JSON is consumed as a flat event alias table:

1. Perf parses each object for the SkylakeX model.
2. Each alias maps directly to one raw event code and unit mask on programmable counters `0,1,2,3`.
3. Users or metrics select the aliases to observe power-license behavior, throttling, interrupt rate, or memory-disambiguation resets.

The four `CORE_POWER.*` entries share `EventCode` `0x28` and differ by `UMask`, so their control flow at PMU-programming time is direct raw-event selection rather than additional MSR setup.

## Dependencies

The file depends on SkylakeX core PMU definitions for event code `0x28`, hardware interrupt event `0xCB`, and memory disambiguation event `0x09`. It also depends on perf's generic event JSON schema for descriptions, counter constraints, event names, unit masks, and sample periods.

Power-related metrics can depend on these aliases to understand AVX license level pressure and throttling. Interrupt and memory-disambiguation events can be used by operating-system or pipeline diagnostic metrics, even though this file does not itself define any metric formulas.

## Integration Points

`other.json` integrates with the broader SkylakeX event map by adding low-volume miscellaneous aliases to `perf list`. The `CORE_POWER.*` entries are especially relevant when interpreting AVX-heavy workloads whose frequency may be clipped by turbo license level. `HW_INTERRUPTS.RECEIVED` can be correlated with OS scheduling or interrupt noise, while `MEMORY_DISAMBIGUATION.HISTORY_RESET` can be correlated with pipeline and memory-ordering stalls.

## Risks

The main risk is semantic over-interpretation. The license-level events count cycles in power-delivery classes; they do not by themselves prove a specific instruction mix unless correlated with instruction and floating-point/vector events. `CORE_POWER.THROTTLE` indicates throttling due to a pending power level request, not every possible frequency or thermal limitation. The file is small and has no special modifiers, so syntax risk is low, but incorrect `UMask` values would collapse distinct power-license aliases into wrong categories.

## Test and Build Signals

Validation should confirm valid JSON and exactly 6 event objects. Perf generation should expose four `CORE_POWER.*` aliases plus `HW_INTERRUPTS.RECEIVED` and `MEMORY_DISAMBIGUATION.HISTORY_RESET` for SkylakeX. Runtime smoke tests can use `perf stat -e` with one of these aliases on compatible hardware; build-time checks should confirm no special PEBS or MSR handling is expected for this file.
